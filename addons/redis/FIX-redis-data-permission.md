# Fix: Redis / Redis Cluster pod CrashLoopBackOff - `/data` Permission denied

> Tài liệu này gồm 2 phần: (1) fix `fsGroup` cho lỗi `/data` Permission denied,
> và (2) fix bổ sung cho container `metrics` để loại rủi ro SCC khi triển khai
> trên OpenShift.

## Triệu chứng

Khi tạo `Cluster` cho `redis-cluster-8` (hoặc `redis-8` standalone), container chính
`redis-cluster` / `redis` bị `CrashLoopBackOff`, exit code 1. Log:

```
touch: cannot touch '/data/users.acl': Permission denied
/scripts/redis-cluster-server-start.sh: line 570: /data/users.acl: Permission denied
...
*** FATAL CONFIG FILE ERROR ***
Can't open the log file: Permission denied
```

## Nguyên nhân

- Image Redis (`quay.io/kubeblocks/apecloud/redis:*`) chạy mặc định với
  `uid=1000(redis) gid=1000(redis)`, không chạy bằng root.
- ComponentDefinition (`templates/cmpd-redis-cluster.yaml`, `templates/cmpd-redis.yaml`)
  không khai báo `securityContext.fsGroup` ở cấp Pod (`spec.runtime`).
- `Cluster` CR (`apps.kubeblocks.io/v1`) không expose field nào để set
  `podSecurityContext`/`fsGroup` từ phía người dùng — phần này chỉ có thể cấu hình
  ở ComponentDefinition.
- Khi PVC được provision mới (ví dụ storageclass dùng CSI driver như
  `proxmox-csi`, hoặc bất kỳ CSI nào không tự chown), thư mục `/data` mặc định
  thuộc về `root:root`, quyền `0755`. Không có `fsGroup` nào được set nên
  kubelet không chown lại volume cho `uid 1000` → container không ghi được vào
  `/data` → crash ngay khi start.
- Đây không phải lỗi cấu hình của người dùng (`Cluster` CR ví dụ vẫn hợp lệ) mà là
  thiếu cấu hình `securityContext` ở ComponentDefinition của addon.

## Thay đổi

1. **`values.yaml`** — thêm value mới `podSecurityContext`, mặc định:
   ```yaml
   podSecurityContext:
     fsGroup: 1000
   ```
   `1000` khớp với gid mặc định của image Redis ở trên.

2. **`templates/cmpd-redis-cluster.yaml`** và **`templates/cmpd-redis.yaml`** —
   render `podSecurityContext` vào `spec.runtime.securityContext` (PodSpec-level):
   ```yaml
   runtime:
   {{- with $.Values.podSecurityContext }}
     securityContext:
   {{ toYaml . | indent 6 }}
   {{- end }}
     initContainers:
       ...
   ```
   Dùng `{{- with }}` nên nếu `podSecurityContext` rỗng (`{}`), block này không
   render gì cả — không có `securityContext` thừa trong PodSpec.

   `redis-sentinel` và `redis-twemproxy` không bị ảnh hưởng (không tái dùng giá
   trị này), vì hai loại workload đó không gặp vấn đề ghi `/data` tương tự (hoặc
   không có volumeClaimTemplates dùng chung pattern).

## Vì sao chọn fsGroup thay vì runAsUser/chown cứng

- Không sửa image (không kiểm soát được Dockerfile của
  `quay.io/kubeblocks/apecloud/redis`).
- Không dùng initContainer chạy `chown` với `runAsUser: 0`, vì trên các cluster
  bắt buộc Pod Security Standards / SCC (OpenShift) việc ép `runAsUser: 0` có
  thể bị từ chối.
- `fsGroup` tận dụng cơ chế chuẩn của Kubernetes: kubelet sẽ tự chown volume về
  group đó trước khi container start (miễn là CSI driver hỗ trợ, ví dụ
  `fsGroupPolicy: ReadWriteOnceWithFSType` hoặc `File`).

## Khi triển khai trên OpenShift

OpenShift dùng SCC (`restricted` / `restricted-v2`) với `fsGroup` strategy
`MustRunAs`, lấy range được gán riêng cho từng namespace
(`openshift.io/sa.scc.supplemental-groups`). Nếu Pod set sẵn một `fsGroup` cố
định (như `1000` ở đây) mà giá trị đó **không** nằm trong range được gán cho
namespace, Pod sẽ bị SCC từ chối tạo.

→ Khi deploy addon này lên OpenShift, override value để tắt phần cấu hình
cứng, để SCC tự gán `fsGroup` phù hợp:

```yaml
# values-openshift.yaml
podSecurityContext: {}
```

```bash
helm upgrade --install kb-addon-redis . -f values-openshift.yaml -n <namespace>
```

OpenShift sẽ tự inject `fsGroup` hợp lệ theo namespace, và do hầu hết CSI
driver trên OpenShift cũng hỗ trợ `fsGroupPolicy`, volume sẽ được chown đúng
mà không cần hard-code giá trị nào trong chart.

## Fix bổ sung: `runAsUser: 1001` cứng trong container `metrics`

### Nguyên nhân

Container `metrics` (exporter, bật mặc định vì `enableMetrics: true`) trong
`templates/cmpd-redis-cluster.yaml` và `templates/cmpd-redis.yaml` set cứng:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1001
```

Trên OpenShift, SCC `restricted`/`restricted-v2` dùng strategy `MustRunAsRange`
cho `runAsUser` — chỉ cho phép UID nằm trong range được cấp riêng cho namespace
(`openshift.io/sa.scc.uid-range`). Một UID cố định như `1001` gần như chắc chắn
nằm ngoài range đó, khiến Pod bị **admission từ chối** (không tạo được, không
chỉ crash như trường hợp `/data`).

### Thay đổi

1. **`values.yaml`** — thêm `metrics.securityContext`, mặc định giữ nguyên hành
   vi cũ:
   ```yaml
   metrics:
     securityContext:
       runAsNonRoot: true
       runAsUser: 1001
   ```

2. **`templates/cmpd-redis-cluster.yaml`** và **`templates/cmpd-redis.yaml`** —
   render từ value thay vì hard-code:
   ```yaml
   - name: metrics
     imagePullPolicy: {{ $.Values.metrics.image.pullPolicy | quote }}
   {{- with $.Values.metrics.securityContext }}
     securityContext:
   {{ toYaml . | indent 10 }}
   {{- end }}
   ```

### Khi triển khai trên OpenShift

Thêm vào cùng `values-openshift.yaml` đã dùng cho `podSecurityContext`:

```yaml
# values-openshift.yaml
podSecurityContext: {}
metrics:
  securityContext: {}
```

Để trống, SCC sẽ tự gán UID hợp lệ trong range của namespace cho container
`metrics`, không cần hard-code.

## Đã kiểm chứng tương thích `restricted-v2`

Test thực tế (không chỉ suy luận) bằng cách chạy image
`quay.io/kubeblocks/apecloud/redis:8.4.4` với securityContext mô phỏng đúng SCC
`restricted-v2`: UID/fsGroup ngẫu nhiên (`1000680000`, không phải `1000`),
`runAsNonRoot: true`, `seccompProfile: RuntimeDefault`,
`allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`. Kết quả: ghi
được `/data`, `redis-server` start và trả lời `PING` bình thường — image đã
được build theo kiểu "arbitrary uid", không phụ thuộc cứng vào uid 1000.

Storage backend đã xác nhận dùng cho môi trường OpenShift đích:

| CSI driver | `fsGroupPolicy` | Ghi chú |
|---|---|---|
| Portworx (`pxd.portworx.com`) | `File` (bản mới) / `ReadWriteOnceWithFSType` (mặc định cũ) | OK cho PVC RWO + Filesystem (đúng loại Redis addon dùng) |
| Dell Unity (`csi-unity.dellemc.com`), protocol **FC (block)** | `ReadWriteOnceWithFSType` | OK cho PVC RWO + Filesystem, không cần tham số gì thêm trong StorageClass |

Lưu ý nếu sau này đổi sang **NFS protocol** trên Dell Unity: cần thêm
`RootClientEnabled: "true"` vào tham số StorageClass, nếu không bước chown
theo `fsGroup` sẽ âm thầm thất bại trên NFS export (root_squash) và tái xuất
hiện lỗi `Permission denied` dù SCC đã gán `fsGroup` đúng. Với FC (đang dùng)
thì không gặp giới hạn này.

## Kiểm chứng

```bash
cd addons/redis
helm dependency build .
helm lint .
helm template . | grep -A3 "^  runtime:" | grep -B1 fsGroup
```

Trên cluster thực tế (namespace `mbfs-kubeblocks`, repo `vibecode/mbfs/mbfs/kubeblocks`):

```bash
helm upgrade kb-addon-redis . -n mbfs-kubeblocks
kubectl get componentdefinition redis-cluster-8-1.0.2 -o jsonpath='{.spec.runtime.securityContext}'
# => {"fsGroup":1000}
```

Sau khi `ComponentDefinition` được cập nhật, các pod mới (hoặc pod bị xoá để
StatefulSet/InstanceSet tạo lại) sẽ ghi được vào `/data` và Redis start thành
công.
