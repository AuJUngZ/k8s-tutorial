# ⚙️ บทที่ 2: การเตรียมเครื่อง (Setup)

ในบทนี้เราจะมาตั้งค่า Kubernetes บน Docker Desktop และตรวจสอบว่า Cluster พร้อมใช้งาน

## 📋 ความต้องการของระบบ

- **Docker Desktop** เวอร์ชัน 4.0 ขึ้นไป
- **RAM** อย่างน้อย 4 GB (แนะนำ 8 GB)
- **Disk Space** อย่างน้อย 10 GB
- **OS**: Windows 10/11, macOS, หรือ Linux

## 🐳 ขั้นตอนที่ 1: เปิด Kubernetes ใน Docker Desktop

### สำหรับ Windows และ macOS

1. เปิด Docker Desktop
2. ไปที่ **Settings** (⚙️ ขวาบน)
3. เลือกเมนู **Kubernetes** ทางด้านซ้าย
4. ✅ เลือก **Enable Kubernetes**
5. คลิก **Apply & Restart**

```
Docker Desktop Settings
│
├─ General
├─ Resources
├─ Docker Engine
├─ Kubernetes ✅
│  └─ [✓] Enable Kubernetes
│     [✓] Show system containers (advanced)
│     [✓] Deploy Docker Stacks to Kubernetes by default
│
└─ Apply & Restart
```

6. รอ Kubernetes เริ่มต้น (ประมาณ 2-5 นาที)
7. เมื่อเสร็จจะมี **Kubernetes running** สีเขียวที่มุมล่างซ้าย

### สำหรับ Linux

ถ้าใช้ Linux ต้องติดตั้ง Kubernetes แยก เช่น:

- **Minikube**
- **Kind** (Kubernetes in Docker)
- **K3s**

## 🔍 ขั้นตอนที่ 2: ตรวจสอบว่า kubectl ใช้งานได้

Docker Desktop จะติดตั้ง `kubectl` มาให้อัตโนมัติ

### ตรวจสอบเวอร์ชันของ kubectl

```bash
kubectl version --client
```

**ผลลัพธ์:**

```
Client Version: v1.28.2
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
```

### ตรวจสอบเวอร์ชันของ Kubernetes Cluster

```bash
kubectl version
```

**ผลลัพธ์:**

```
Client Version: v1.28.2
Server Version: v1.28.2
```

✅ ถ้าเห็น Server Version แสดงว่าเชื่อมต่อกับ Cluster ได้แล้ว

## 🏥 ขั้นตอนที่ 3: ตรวจสอบสถานะ Cluster

### ดูข้อมูล Cluster

```bash
kubectl cluster-info
```

**ผลลัพธ์:**

```
Kubernetes control plane is running at https://kubernetes.docker.internal:6443
CoreDNS is running at https://kubernetes.docker.internal:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

✅ ถ้าเห็นข้อความด้านบน แสดงว่า Cluster ทำงานปกติ

### ตรวจสอบ Nodes

```bash
kubectl get nodes
```

**ผลลัพธ์:**

```
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   10d   v1.28.2
```

- **NAME**: ชื่อของ Node
- **STATUS**: `Ready` = พร้อมใช้งาน
- **ROLES**: `control-plane` = Master Node
- **VERSION**: เวอร์ชัน Kubernetes

✅ ถ้า STATUS เป็น `Ready` แสดงว่า Node พร้อมใช้งาน

### ดูรายละเอียด Node

```bash
kubectl describe node docker-desktop
```

**ผลลัพธ์:** (ตัวอย่าง)

```
Name:               docker-desktop
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=docker-desktop
                    kubernetes.io/os=linux
                    node-role.kubernetes.io/control-plane=
Annotations:        kubeadm.alpha.kubernetes.io/cri-socket: unix:///var/run/cri-dockerd.sock
                    node.alpha.kubernetes.io/ttl: 0
Capacity:
  cpu:                8
  memory:             8193504Ki
  pods:               110
Allocatable:
  cpu:                8
  memory:             8091104Ki
  pods:               110
Conditions:
  Type             Status
  ----             ------
  MemoryPressure   False
  DiskPressure     False
  PIDPressure      False
  Ready            True
```

**คำอธิบาย:**

- **Capacity**: ทรัพยากรทั้งหมดของ Node (CPU, Memory, จำนวน Pods สูงสุด)
- **Allocatable**: ทรัพยากรที่สามารถใช้งานได้จริง
- **Conditions**: สถานะต่างๆ ของ Node

## 🎯 ขั้นตอนที่ 4: ทำความเข้าใจ Context

**Context** คือการตั้งค่าว่า `kubectl` จะเชื่อมต่อไปยัง Cluster ไหน

### ดู Context ทั้งหมด

```bash
kubectl config get-contexts
```

**ผลลัพธ์:**

```
CURRENT   NAME             CLUSTER          AUTHINFO         NAMESPACE
*         docker-desktop   docker-desktop   docker-desktop
```

- **CURRENT** (\*): Context ที่กำลังใช้งานอยู่
- **NAME**: ชื่อของ Context
- **CLUSTER**: ชื่อของ Cluster
- **NAMESPACE**: Namespace เริ่มต้น (ถ้าไม่มีคือ `default`)

### ดู Context ปัจจุบัน

```bash
kubectl config current-context
```

**ผลลัพธ์:**

```
docker-desktop
```

### สลับ Context (ถ้ามีหลาย Cluster)

```bash
kubectl config use-context <context-name>
```

**ตัวอย่าง:**

```bash
kubectl config use-context docker-desktop
```

**ผลลัพธ์:**

```
Switched to context "docker-desktop".
```

📝 **Note:** Docker Desktop จะมี Context เดียวชื่อ `docker-desktop` ถ้าคุณมี Cluster อื่นๆ เช่น Minikube, GKE, EKS จะมี Context เพิ่ม

## 🧪 ขั้นตอนที่ 5: ทดสอบสร้าง Pod แรก

มาลองสร้าง Pod เพื่อทดสอบว่า Cluster ใช้งานได้จริง

```bash
kubectl run test-nginx --image=nginx --port=80
```

**ผลลัพธ์:**

```
pod/test-nginx created
```

### ตรวจสอบ Pod

```bash
kubectl get pods
```

**ผลลัพธ์:**

```
NAME         READY   STATUS    RESTARTS   AGE
test-nginx   1/1     Running   0          10s
```

- **READY**: `1/1` = 1 container พร้อมใช้งานจาก 1 container ทั้งหมด
- **STATUS**: `Running` = Pod ทำงานอยู่
- **RESTARTS**: จำนวนครั้งที่ Container restart
- **AGE**: อายุของ Pod

### ดูรายละเอียด Pod

```bash
kubectl describe pod test-nginx
```

### ลบ Pod ทดสอบ

```bash
kubectl delete pod test-nginx
```

**ผลลัพธ์:**

```
pod "test-nginx" deleted
```

## 📦 ขั้นตอนที่ 6: ทำความเข้าใจ Namespaces

**Namespace** = แบ่งกลุ่ม Resources ใน Cluster (เหมือนโฟลเดอร์)

### ดู Namespaces ทั้งหมด

```bash
kubectl get namespaces
```

หรือ

```bash
kubectl get ns
```

**ผลลัพธ์:**

```
NAME              STATUS   AGE
default           Active   10d
kube-node-lease   Active   10d
kube-public       Active   10d
kube-system       Active   10d
```

**คำอธิบาย:**

- **default**: Namespace เริ่มต้น สำหรับ Resources ที่ไม่ได้ระบุ namespace
- **kube-system**: เก็บ System components ของ Kubernetes
- **kube-public**: เก็บ Resources ที่เปิดให้ทุกคนเข้าถึงได้
- **kube-node-lease**: ใช้สำหรับ Node heartbeat

### ดู Pods ใน Namespace kube-system

```bash
kubectl get pods -n kube-system
```

**ผลลัพธ์:**

```
NAME                                     READY   STATUS    RESTARTS   AGE
coredns-5dd5756b68-7xkqm                 1/1     Running   0          10d
coredns-5dd5756b68-qwxyz                 1/1     Running   0          10d
etcd-docker-desktop                      1/1     Running   0          10d
kube-apiserver-docker-desktop            1/1     Running   0          10d
kube-controller-manager-docker-desktop   1/1     Running   0          10d
kube-proxy-abcde                         1/1     Running   0          10d
kube-scheduler-docker-desktop            1/1     Running   0          10d
storage-provisioner                      1/1     Running   0          10d
vpnkit-controller                        1/1     Running   0          10d
```

นี่คือ System Pods ของ Kubernetes ที่เราเห็นใน Architecture (API Server, Scheduler, Controller, etcd, ฯลฯ)

### สร้าง Namespace ใหม่

```bash
kubectl create namespace dev
```

**ผลลัพธ์:**

```
namespace/dev created
```

### ตั้งค่า Namespace เริ่มต้น

```bash
kubectl config set-context --current --namespace=dev
```

**ผลลัพธ์:**

```
Context "docker-desktop" modified.
```

จากนี้ `kubectl` จะใช้ namespace `dev` เป็นค่าเริ่มต้น

### เปลี่ยนกลับไปใช้ default

```bash
kubectl config set-context --current --namespace=default
```

## 🛠️ คำสั่ง kubectl พื้นฐานที่ควรรู้

| คำสั่ง                                 | คำอธิบาย                 |
| -------------------------------------- | ------------------------ |
| `kubectl get <resource>`               | ดูรายการ resources       |
| `kubectl describe <resource> <name>`   | ดูรายละเอียดของ resource |
| `kubectl create <resource>`            | สร้าง resource ใหม่      |
| `kubectl apply -f <file>`              | Apply manifest YAML      |
| `kubectl delete <resource> <name>`     | ลบ resource              |
| `kubectl logs <pod-name>`              | ดู logs ของ Pod          |
| `kubectl exec <pod-name> -- <command>` | รันคำสั่งใน Pod          |

### รูปแบบคำสั่ง kubectl

```bash
kubectl [command] [TYPE] [NAME] [flags]
```

**ตัวอย่าง:**

```bash
kubectl get pods
kubectl get pod nginx-pod
kubectl get pods -n kube-system
kubectl get pods -o wide
kubectl get pods --all-namespaces
```

### Output Formats

```bash
# แสดงแบบ Table (default)
kubectl get pods

# แสดงแบบ YAML
kubectl get pod nginx-pod -o yaml

# แสดงแบบ JSON
kubectl get pod nginx-pod -o json

# แสดงแบบ Wide (ข้อมูลเพิ่มเติม)
kubectl get pods -o wide

# แสดงเฉพาะชื่อ
kubectl get pods -o name
```

## ✅ ตรวจสอบว่าพร้อมหรือยัง - Checklist

ก่อนไปต่อบทถัดไป ตรวจสอบว่าทำได้ครบทุกข้อ:

- [ ] Docker Desktop ติดตั้งและ Kubernetes เปิดใช้งานแล้ว
- [ ] `kubectl version` แสดงทั้ง Client และ Server version
- [ ] `kubectl cluster-info` แสดงว่า Cluster ทำงานอยู่
- [ ] `kubectl get nodes` แสดง Status `Ready`
- [ ] สร้างและลบ Pod ทดสอบได้
- [ ] เข้าใจ Context และ Namespace

## 🚨 การแก้ปัญหาเบื้องต้น

### ปัญหา: kubectl ไม่พบคำสั่ง

**วิธีแก้ (Windows):**

```powershell
# ตรวจสอบว่า Docker Desktop ติดตั้ง kubectl แล้ว
Get-Command kubectl
```

ถ้าไม่เจอ ให้ติดตั้งด้วย:

```powershell
# ใช้ Chocolatey
choco install kubernetes-cli

# หรือ Download จาก kubernetes.io
```

### ปัญหา: Context ไม่ถูกต้อง

```bash
# ดู Context ทั้งหมด
kubectl config get-contexts

# สลับไปใช้ docker-desktop
kubectl config use-context docker-desktop
```

### ปัญหา: Node ไม่ Ready

```bash
# ตรวจสอบรายละเอียด
kubectl describe node docker-desktop

# ลอง Restart Docker Desktop
```

### ปัญหา: Connection refused

```bash
# ตรวจสอบว่า Kubernetes เปิดอยู่ใน Docker Desktop Settings
# ลอง Reset Kubernetes Cluster ใน Docker Desktop Settings
```

## 📚 สรุปบทที่ 2

✅ เปิด Kubernetes ใน Docker Desktop แล้ว  
✅ ตรวจสอบว่า Cluster ทำงานปกติด้วย `kubectl cluster-info`  
✅ เข้าใจ Context และ Namespace  
✅ ทดสอบสร้าง Pod ได้แล้ว  
✅ รู้จักคำสั่ง kubectl พื้นฐาน

---

**ถัดไป:** [บทที่ 3: Pods - หน่วยพื้นฐานของ Kubernetes](./03-pods.md) 🐳
