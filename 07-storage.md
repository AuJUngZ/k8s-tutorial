# 💾 บทที่ 7: Storage ใน Kubernetes

## 📖 ปัญหาของ Container Storage

### Container มี Filesystem แบบ Ephemeral (ชั่วคราว)

```
❌ ปัญหา:
   - Container ลบ → ข้อมูลหายหมด
   - Container restart → ข้อมูลหายหมด
   - ไม่สามารถแชร์ข้อมูลระหว่าง Containers ได้

✅ Volume แก้ปัญหา:
   - เก็บข้อมูลถาวร (persistent)
   - แชร์ข้อมูลระหว่าง Containers ใน Pod
   - แชร์ข้อมูลระหว่าง Pods
```

## 🎯 Volume Types ใน Kubernetes

Kubernetes รองรับ Volume หลายประเภท:

| Volume Type          | คำอธิบาย                    | Lifetime      | Use Case                 |
| -------------------- | --------------------------- | ------------- | ------------------------ |
| **emptyDir**         | Directory ว่างๆ             | Pod lifetime  | Temporary data, cache    |
| **hostPath**         | Mount directory จาก Node    | Node lifetime | Node-specific data       |
| **PersistentVolume** | Storage ถาวร                | Independent   | Databases, file storage  |
| **ConfigMap**        | Configuration data          | Independent   | App config               |
| **Secret**           | Sensitive data              | Independent   | Passwords, tokens        |
| **NFS**              | Network File System         | Independent   | Shared storage           |
| **Cloud Storage**    | AWS EBS, GCP PD, Azure Disk | Independent   | Cloud persistent storage |

## 1️⃣ emptyDir Volume

**emptyDir** = Directory ว่างๆ ที่ถูกสร้างเมื่อ Pod สร้าง และลบเมื่อ Pod ลบ

### ใช้เมื่อไหร่?

- 💾 **Temporary storage** (cache, scratch space)
- 🔄 **แชร์ข้อมูลระหว่าง Containers** ใน Pod เดียวกัน
- 📝 **Log processing** (container 1 write logs, container 2 read logs)

### ตัวอย่างที่ 1: แชร์ข้อมูลระหว่าง Containers

```yaml
# emptydir-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-pod
spec:
  containers:
    - name: writer
      image: busybox:1.28
      command:
        ["sh", "-c", 'echo "Hello from writer" > /data/hello.txt && sleep 3600']
      volumeMounts:
        - name: shared-data
          mountPath: /data

    - name: reader
      image: busybox:1.28
      command:
        ["sh", "-c", "while true; do cat /data/hello.txt; sleep 10; done"]
      volumeMounts:
        - name: shared-data
          mountPath: /data

  volumes:
    - name: shared-data
      emptyDir: {} # สร้าง emptyDir volume
```

**Apply:**

```bash
kubectl apply -f emptydir-pod.yaml
```

**ตรวจสอบ:**

```bash
# ดู logs ของ reader container
kubectl logs emptydir-pod -c reader
```

**ผลลัพธ์:**

```
Hello from writer
Hello from writer
...
```

### ตัวอย่างที่ 2: emptyDir บน RAM (Memory)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache-pod
spec:
  containers:
    - name: app
      image: nginx:1.27-alpine
      volumeMounts:
        - name: cache
          mountPath: /cache

  volumes:
    - name: cache
      emptyDir:
        medium: Memory # ใช้ RAM แทนดิสก์ (เร็วกว่า)
        sizeLimit: 512Mi # จำกัดขนาด
```

**Apply:**

```bash
kubectl apply -f cache-pod.yaml
```

### ทดสอบ

```bash
# Exec เข้า Pod
kubectl exec -it emptydir-pod -c writer -- sh

# เขียนไฟล์
echo "Test data" > /data/test.txt

# อ่านไฟล์ (จาก container อื่น)
kubectl exec emptydir-pod -c reader -- cat /data/test.txt
```

**ผลลัพธ์:**

```
Test data
```

### ลบ Pod

```bash
kubectl delete pod emptydir-pod
```

ข้อมูลใน emptyDir จะหายไปด้วย

## 2️⃣ hostPath Volume

**hostPath** = Mount directory หรือไฟล์จาก Node เข้ามาใน Pod

```
┌──────────────────────────────┐
│          Node                 │
│                               │
│  /var/log/app/               │ ← Directory บน Node
│       │                       │
│       │ Mount                 │
│       ▼                       │
│  ┌──────────┐                │
│  │   Pod    │                │
│  │          │                │
│  │ /logs    │                │
│  └──────────┘                │
└──────────────────────────────┘
```

### ⚠️ ข้อควรระวัง

- ข้อมูลอยู่บน Node → ถ้า Pod ย้าย Node ข้อมูลก็จะไม่ตาม
- ใช้เฉพาะกรณีจำเป็น (เช่น DaemonSet, Node-specific data)
- **ไม่แนะนำสำหรับ Production** (ใช้ PersistentVolume แทน)

### ตัวอย่าง: Mount logs จาก Node

```yaml
# hostpath-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-pod
spec:
  containers:
    - name: app
      image: busybox:1.28
      command:
        [
          "sh",
          "-c",
          "while true; do echo $(date) >> /logs/app.log; sleep 5; done",
        ]
      volumeMounts:
        - name: log-volume
          mountPath: /logs

  volumes:
    - name: log-volume
      hostPath:
        path: /tmp/pod-logs # Path บน Node
        type: DirectoryOrCreate # สร้าง directory ถ้ายังไม่มี
```

**hostPath types:**

- `DirectoryOrCreate`: สร้าง directory ถ้ายังไม่มี
- `Directory`: ต้องมี directory อยู่แล้ว
- `FileOrCreate`: สร้างไฟล์ถ้ายังไม่มี
- `File`: ต้องมีไฟล์อยู่แล้ว
- `Socket`: Unix socket
- `CharDevice`: Character device
- `BlockDevice`: Block device

**Apply:**

```bash
kubectl apply -f hostpath-pod.yaml
```

### ตรวจสอบไฟล์บน Node

**Docker Desktop (Windows):**

```powershell
# เข้า Docker Desktop VM
docker run -it --rm --privileged --pid=host alpine nsenter -t 1 -m -u -n -i sh

# ดูไฟล์
cat /tmp/pod-logs/app.log
```

**Docker Desktop (Mac/Linux):**

```bash
docker run -it --rm --privileged --pid=host alpine nsenter -t 1 -m -u -n -i sh
cat /tmp/pod-logs/app.log
```

**Minikube:**

```bash
minikube ssh
cat /tmp/pod-logs/app.log
```

## 3️⃣ PersistentVolume (PV) และ PersistentVolumeClaim (PVC)

### ทำไมต้องมี PV และ PVC?

```
❌ ปัญหาของ emptyDir และ hostPath:
   - ข้อมูลหายเมื่อ Pod ลบ
   - ผูกติดกับ Node
   - ไม่เหมาะกับ Production

✅ PV และ PVC แก้ปัญหา:
   - Storage ถาวร (persistent)
   - ไม่ผูกติดกับ Pod หรือ Node
   - แยก Storage จากการจัดการ Pod
```

### PV vs PVC

```
┌────────────────────────────────────────┐
│  Cluster Admin                         │
│  ├─ สร้าง PersistentVolume (PV)       │
│  └─ กำหนด Storage capacity, type      │
└────────────────┬───────────────────────┘
                 │
                 │ Provides
                 ▼
┌────────────────────────────────────────┐
│  Storage Pool                          │
│  ├─ PV-1 (10Gi)                       │
│  ├─ PV-2 (20Gi)                       │
│  └─ PV-3 (50Gi)                       │
└────────────────┬───────────────────────┘
                 │
                 │ Claim
                 ▼
┌────────────────────────────────────────┐
│  Developer                             │
│  ├─ สร้าง PersistentVolumeClaim (PVC) │
│  └─ ขอ Storage 10Gi                   │
└────────────────┬───────────────────────┘
                 │
                 │ Use
                 ▼
┌────────────────────────────────────────┐
│  Pod                                   │
│  └─ Mount PVC เข้ามาใช้งาน            │
└────────────────────────────────────────┘
```

**สรุป:**

- **PV** (PersistentVolume) = Storage ที่ Admin เตรียมไว้
- **PVC** (PersistentVolumeClaim) = การขอใช้ Storage จาก Developer
- **Pod** = ใช้ PVC ใน volumeMounts

### ตัวอย่าง: PV + PVC + Pod

#### 1. สร้าง PersistentVolume

```yaml
# mysql-pv.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi # ขนาด storage
  accessModes:
    - ReadWriteOnce # Access mode (RWO, ROX, RWX)
  persistentVolumeReclaimPolicy: Retain # Retain, Delete, Recycle
  hostPath: # ใช้ hostPath (สำหรับ testing)
    path: /data/mysql
    type: DirectoryOrCreate
```

**Access Modes:**

- **ReadWriteOnce (RWO)**: Mount ได้แค่ Node เดียว (read-write)
- **ReadOnlyMany (ROX)**: Mount ได้หลาย Nodes (read-only)
- **ReadWriteMany (RWX)**: Mount ได้หลาย Nodes (read-write)

**Reclaim Policy:**

- **Retain**: เก็บข้อมูลไว้หลังลบ PVC
- **Delete**: ลบข้อมูลหลังลบ PVC
- **Recycle**: ล้างข้อมูลแล้วนำกลับมาใช้ใหม่ (deprecated)

**Apply:**

```bash
kubectl apply -f mysql-pv.yaml
```

#### 2. สร้าง PersistentVolumeClaim

```yaml
# mysql-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce # ต้องตรงกับ PV
  resources:
    requests:
      storage: 5Gi # ขอ storage 5Gi
```

**Apply:**

```bash
kubectl apply -f mysql-pvc.yaml
```

**ตรวจสอบ:**

```bash
kubectl get pv
```

**ผลลัพธ์:**

```
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM               STORAGECLASS   AGE
mysql-pv   5Gi        RWO            Retain           Bound    default/mysql-pvc                  2m
```

- **STATUS = Bound**: PVC ถูก bind กับ PV แล้ว

```bash
kubectl get pvc
```

**ผลลัพธ์:**

```
NAME        STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
mysql-pvc   Bound    mysql-pv   5Gi        RWO                           1m
```

#### 3. สร้าง Pod ที่ใช้ PVC

```yaml
# mysql-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-pod
spec:
  containers:
    - name: mysql
      image: mysql:8.0
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: "mypassword"
      ports:
        - containerPort: 3306
      volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql

  volumes:
    - name: mysql-storage
      persistentVolumeClaim:
        claimName: mysql-pvc # ใช้ PVC ที่สร้างไว้
```

**Apply:**

```bash
kubectl apply -f mysql-pod.yaml
```

**ตรวจสอบ:**

```bash
kubectl get pod mysql-pod
```

#### 4. ทดสอบ Persistent Data

```bash
# Exec เข้า MySQL
kubectl exec -it mysql-pod -- mysql -uroot -pmypassword

# สร้าง Database
CREATE DATABASE testdb;
SHOW DATABASES;
EXIT;
```

**ลบ Pod:**

```bash
kubectl delete pod mysql-pod
```

**สร้าง Pod ใหม่:**

```bash
kubectl apply -f mysql-pod.yaml
```

**ตรวจสอบว่า Database ยังอยู่:**

```bash
kubectl exec -it mysql-pod -- mysql -uroot -pmypassword -e "SHOW DATABASES;"
```

**ผลลัพธ์:**

```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| testdb             | ← Database ที่สร้างยังอยู่!
+--------------------+
```

✅ ข้อมูลยังคงอยู่แม้ Pod ถูกลบและสร้างใหม่!

### PV Lifecycle

```
┌──────────────┐
│  Available   │  ← PV สร้างใหม่ (ยังไม่ถูกใช้)
└──────┬───────┘
       │ PVC bind
       ▼
┌──────────────┐
│    Bound     │  ← PV ถูก bind กับ PVC แล้ว
└──────┬───────┘
       │ PVC ถูกลบ
       ▼
┌──────────────┐
│   Released   │  ← PV ว่างแต่ยังมีข้อมูลเก่า
└──────┬───────┘
       │ Reclaim
       ▼
┌──────────────┐  ┌──────────────┐
│  Available   │  │   Deleted    │
│  (Recycle)   │  │  (Delete)    │
└──────────────┘  └──────────────┘
```

## 4️⃣ StorageClass (Dynamic Provisioning)

**ปัญหาของ Static Provisioning:**

- Admin ต้องสร้าง PV ล่วงหน้า
- Developer ต้องรอ Admin สร้าง PV

**StorageClass แก้ปัญหา:**

- สร้าง PV อัตโนมัติเมื่อมี PVC
- Developer สร้าง PVC → PV ถูกสร้างทันที

### ตัวอย่าง StorageClass

**Docker Desktop มี StorageClass default:**

```bash
kubectl get storageclass
```

**ผลลัพธ์:**

```
NAME                 PROVISIONER          RECLAIMPOLICY   VOLUMEBINDINGMODE   AGE
hostpath (default)   docker.io/hostpath   Delete          Immediate           10d
```

### สร้าง PVC ที่ใช้ StorageClass

```yaml
# dynamic-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: hostpath # ใช้ StorageClass
  resources:
    requests:
      storage: 1Gi
```

**Apply:**

```bash
kubectl apply -f dynamic-pvc.yaml
```

**ตรวจสอบ:**

```bash
kubectl get pvc dynamic-pvc
```

**ผลลัพธ์:**

```
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
dynamic-pvc   Bound    pvc-abc123-def456-ghi789                  1Gi        RWO            hostpath       10s
```

PV ถูกสร้างอัตโนมัติ! 🎉

```bash
kubectl get pv
```

**ผลลัพธ์:**

```
NAME                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                 STORAGECLASS   AGE
pvc-abc123-def456-ghi789    1Gi        RWO            Delete           Bound    default/dynamic-pvc   hostpath       20s
```

### ตัวอย่าง: Deployment + PVC

```yaml
# webapp-with-storage.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: webapp-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 1 # ⚠️ PVC (RWO) ใช้ได้แค่ Node เดียว → replicas = 1
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: webapp
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: webapp-pvc
```

**Apply:**

```bash
kubectl apply -f webapp-with-storage.yaml
```

## 🗑️ ลบ Storage Resources

### ลบ Pod

```bash
kubectl delete pod mysql-pod
```

PVC และ PV ยังคงอยู่

### ลบ PVC

```bash
kubectl delete pvc mysql-pvc
```

- ถ้า PV มี `reclaimPolicy: Delete` → PV จะถูกลบด้วย
- ถ้า PV มี `reclaimPolicy: Retain` → PV จะยังอยู่ (STATUS = Released)

### ลบ PV

```bash
kubectl delete pv mysql-pv
```

### ลบทั้งหมด

```bash
kubectl delete -f mysql-pod.yaml
kubectl delete -f mysql-pvc.yaml
kubectl delete -f mysql-pv.yaml
```

## 📚 สรุปคำสั่งสำคัญ

| คำสั่ง                        | คำอธิบาย                  |
| ----------------------------- | ------------------------- |
| `kubectl get pv`              | ดู PersistentVolumes      |
| `kubectl get pvc`             | ดู PersistentVolumeClaims |
| `kubectl describe pv <name>`  | ดูรายละเอียด PV           |
| `kubectl describe pvc <name>` | ดูรายละเอียด PVC          |
| `kubectl get storageclass`    | ดู StorageClasses         |
| `kubectl delete pvc <name>`   | ลบ PVC                    |
| `kubectl delete pv <name>`    | ลบ PV                     |

## 📊 เปรียบเทียบ Volume Types

| Volume Type   | Lifetime    | Shared          | Persistent | Use Case          |
| ------------- | ----------- | --------------- | ---------- | ----------------- |
| **emptyDir**  | Pod         | ใน Pod          | ❌         | Temp files, cache |
| **hostPath**  | Node        | ❌              | ⚠️         | DaemonSet, logs   |
| **PV/PVC**    | Independent | ตาม Access Mode | ✅         | Databases, files  |
| **ConfigMap** | Independent | ✅              | ✅         | Configuration     |
| **Secret**    | Independent | ✅              | ✅         | Passwords, keys   |

## 🎯 สรุปบทที่ 7

✅ **emptyDir** - Temporary storage ภายใน Pod  
✅ **hostPath** - Mount directory จาก Node (ไม่แนะนำ Production)  
✅ **PV/PVC** - Persistent storage ถาวร (แนะนำ Production)  
✅ **StorageClass** - สร้าง PV อัตโนมัติ (Dynamic Provisioning)  
✅ **Access Modes** - RWO (single node), ROX (multiple nodes read), RWX (multiple nodes read-write)

📝 **Best Practice:**

- ใช้ **PV/PVC** สำหรับข้อมูลสำคัญ
- ใช้ **emptyDir** สำหรับ temporary data
- ใช้ **StorageClass** เพื่อ Dynamic Provisioning
- ตั้ง **reclaimPolicy: Retain** สำหรับข้อมูลสำคัญ
- กำหนด **resource limits** ให้ชัดเจน

---

**ถัดไป:** [บทที่ 8: Configuration Management](./08-configuration.md) ⚙️
