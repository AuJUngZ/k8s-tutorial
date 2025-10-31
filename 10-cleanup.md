# 🧹 บทที่ 10: Clean-up และสรุป

## 🎯 การทำความสะอาด Kubernetes Cluster

หลังจากทำ Workshop เสร็จแล้ว สิ่งสำคัญคือต้องลบ Resources ที่ไม่ใช้ออก เพื่อไม่ให้เปลือง CPU, Memory และ Storage

## 🗑️ ลบ Resources ตามขั้นตอน

### ขั้นตอนที่ 1: ตรวจสอบ Resources ทั้งหมด

```bash
# ดู Namespaces ทั้งหมด
kubectl get namespaces

# ดู Resources ใน Namespace blog-app
kubectl get all -n blog-app

# ดู ConfigMaps
kubectl get configmap -n blog-app

# ดู Secrets
kubectl get secret -n blog-app

# ดู PVCs
kubectl get pvc -n blog-app

# ดู PVs
kubectl get pv
```

### ขั้นตอนที่ 2: ลบ Deployments และ StatefulSets

```bash
# ลบ Frontend Deployment
kubectl delete deployment frontend -n blog-app

# ลบ MySQL StatefulSet
kubectl delete statefulset mysql -n blog-app

# ตรวจสอบว่า Pods ถูกลบแล้ว
kubectl get pods -n blog-app
```

### ขั้นตอนที่ 3: ลบ Services

```bash
# ลบ Services ทั้งหมด
kubectl delete service frontend-service -n blog-app
kubectl delete service mysql-service -n blog-app

# ตรวจสอบ
kubectl get service -n blog-app
```

### ขั้นตอนที่ 4: ลบ ConfigMaps

```bash
# ลบ ConfigMaps
kubectl delete configmap frontend-config -n blog-app
kubectl delete configmap frontend-html -n blog-app

# ตรวจสอบ
kubectl get configmap -n blog-app
```

### ขั้นตอนที่ 5: ลบ Secrets

```bash
# ลบ Secrets
kubectl delete secret mysql-secret -n blog-app

# ตรวจสอบ
kubectl get secret -n blog-app
```

### ขั้นตอนที่ 6: ลบ PersistentVolumeClaims

```bash
# ลบ PVC
kubectl delete pvc mysql-pvc -n blog-app

# ตรวจสอบ PVCs
kubectl get pvc -n blog-app

# ตรวจสอบ PVs (อาจถูกลบอัตโนมัติถ้า reclaimPolicy: Delete)
kubectl get pv
```

⚠️ **สำคัญ:** PVC ถูกลบแล้ว แต่ PV อาจยังอยู่ (ถ้า reclaimPolicy: Retain)

ลบ PV ด้วยตนเอง:

```bash
kubectl delete pv <pv-name>
```

### ขั้นตอนที่ 7: ลบ Namespace

```bash
# ลบ Namespace (จะลบทุกอย่างใน Namespace)
kubectl delete namespace blog-app

# ตรวจสอบ
kubectl get namespace blog-app
```

**ผลลัพธ์:**

```
Error from server (NotFound): namespaces "blog-app" not found
```

✅ Namespace ถูกลบแล้ว!

## 🚀 วิธีลบแบบเร็ว (ใช้ไฟล์ YAML)

ถ้าคุณยัง apply จากไฟล์ YAML อยู่:

```bash
# ลบตามลำดับย้อนกลับ
kubectl delete -f 05-frontend.yaml
kubectl delete -f 04-mysql.yaml
kubectl delete -f 03-mysql-storage.yaml
kubectl delete -f 02-mysql-secret.yaml
kubectl delete configmap frontend-html -n blog-app
kubectl delete -f 01-namespace.yaml
```

หรือ ลบทั้งหมดพร้อมกัน:

```bash
kubectl delete -f .
```

(จะลบทุกไฟล์ YAML ใน directory ปัจจุบัน)

## 🧹 ลบ Resources ใน Namespace อื่นๆ

### ลบ Resources ใน default namespace

```bash
# ดู Resources ทั้งหมด
kubectl get all

# ลบ Deployments
kubectl delete deployment <deployment-name>

# ลบ Services
kubectl delete service <service-name>

# ลบ ConfigMaps
kubectl delete configmap <configmap-name>

# ลบ Secrets
kubectl delete secret <secret-name>

# ลบ PVCs
kubectl delete pvc <pvc-name>
```

### ลบทุก Resources ใน default namespace

```bash
kubectl delete all --all
```

⚠️ **ระวัง:** จะลบ Pods, Services, Deployments, ReplicaSets ทั้งหมด (แต่ไม่ลบ ConfigMaps, Secrets, PVCs)

### ลบทุกอย่างรวม ConfigMaps, Secrets, PVCs

```bash
kubectl delete all,configmap,secret,pvc --all
```

## 🔍 ตรวจสอบว่า Cluster สะอาดแล้ว

### ตรวจสอบ Pods

```bash
kubectl get pods --all-namespaces
```

**ผลลัพธ์:** (ควรเหลือแค่ System Pods)

```
NAMESPACE     NAME                                     READY   STATUS    RESTARTS   AGE
kube-system   coredns-5dd5756b68-7xkqm                 1/1     Running   0          10d
kube-system   coredns-5dd5756b68-qwxyz                 1/1     Running   0          10d
kube-system   etcd-docker-desktop                      1/1     Running   0          10d
kube-system   kube-apiserver-docker-desktop            1/1     Running   0          10d
kube-system   kube-controller-manager-docker-desktop   1/1     Running   0          10d
kube-system   kube-proxy-abcde                         1/1     Running   0          10d
kube-system   kube-scheduler-docker-desktop            1/1     Running   0          10d
kube-system   storage-provisioner                      1/1     Running   0          10d
kube-system   vpnkit-controller                        1/1     Running   0          10d
```

### ตรวจสอบ Services

```bash
kubectl get services --all-namespaces
```

**ผลลัพธ์:**

```
NAMESPACE     NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
default       kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP                  10d
kube-system   kube-dns     ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP   10d
```

### ตรวจสอบ Deployments

```bash
kubectl get deployments --all-namespaces
```

**ผลลัพธ์:**

```
NAMESPACE     NAME      READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   coredns   2/2     2            2           10d
```

### ตรวจสอบ StatefulSets

```bash
kubectl get statefulsets --all-namespaces
```

**ผลลัพธ์:**

```
No resources found
```

### ตรวจสอบ PVCs

```bash
kubectl get pvc --all-namespaces
```

**ผลลัพธ์:**

```
No resources found
```

### ตรวจสอบ PVs

```bash
kubectl get pv
```

**ผลลัพธ์:**

```
No resources found
```

✅ Cluster สะอาดแล้ว!

## 🔄 รีเซ็ต Kubernetes Cluster

ถ้าต้องการเริ่มต้นใหม่หมด:

### Docker Desktop

1. เปิด Docker Desktop
2. ไปที่ **Settings** → **Kubernetes**
3. คลิก **Reset Kubernetes Cluster**
4. ยืนยัน **Reset**
5. รอให้ Kubernetes restart

⚠️ **ระวัง:** จะลบทุกอย่างใน Cluster (Pods, Services, Volumes, ฯลฯ)

### Minikube

```bash
# ลบ Cluster
minikube delete

# สร้าง Cluster ใหม่
minikube start
```

## 📊 ตรวจสอบ Resource Usage

### ดู Disk Usage

**Docker Desktop:**

```powershell
# Windows PowerShell
docker system df
```

**ผลลัพธ์:**

```
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          10        5         2.5GB     1.2GB (48%)
Containers      15        3         500MB     300MB (60%)
Local Volumes   20        10        5GB       2GB (40%)
Build Cache     0         0         0B        0B
```

### ทำความสะอาด Docker

```bash
# ลบ Containers ที่หยุดแล้ว
docker container prune -f

# ลบ Images ที่ไม่ได้ใช้
docker image prune -a -f

# ลบ Volumes ที่ไม่ได้ใช้
docker volume prune -f

# ลบทุกอย่างที่ไม่ได้ใช้
docker system prune -a --volumes -f
```

⚠️ **ระวัง:** จะลบ images, containers, volumes ที่ไม่ได้ใช้ทั้งหมด

## 📝 Checklist สำหรับ Clean-up

ก่อนปิด Workshop ตรวจสอบว่าทำครบทุกข้อ:

- [ ] ลบ Deployments และ StatefulSets
- [ ] ลบ Services
- [ ] ลบ ConfigMaps
- [ ] ลบ Secrets
- [ ] ลบ PersistentVolumeClaims
- [ ] ลบ PersistentVolumes (ถ้ายังมี)
- [ ] ลบ Namespaces ที่สร้างเอง
- [ ] ตรวจสอบว่าไม่มี Resources เหลืออยู่
- [ ] (Optional) ทำความสะอาด Docker images และ volumes

## 🎓 สรุป Workshop

ยินดีด้วย! 🎉 คุณได้เรียนจบ Kubernetes Workshop สำหรับผู้เริ่มต้นแล้ว!

### 📚 สิ่งที่เราได้เรียนรู้

#### บทที่ 1: บทนำเกี่ยวกับ Kubernetes

✅ Kubernetes คืออะไร และทำไมต้องใช้  
✅ สถาปัตยกรรมของ Kubernetes (Control Plane, Worker Nodes)  
✅ แนวคิด Declarative Configuration

#### บทที่ 2: การเตรียมเครื่อง

✅ เปิด Kubernetes ใน Docker Desktop  
✅ ใช้งาน kubectl  
✅ เข้าใจ Context และ Namespace

#### บทที่ 3: Pods

✅ Pod คือหน่วยเล็กที่สุดของ Kubernetes  
✅ สร้าง Pod ด้วยคำสั่งและ YAML  
✅ ตรวจสอบและ debug Pods

#### บทที่ 4: Deployments

✅ Deployment จัดการ Pods อัตโนมัติ  
✅ Scaling, Rolling Update, Rollback  
✅ Health Checks (Liveness และ Readiness Probes)

#### บทที่ 5: Controllers

✅ ReplicaSet, StatefulSet, DaemonSet  
✅ เลือก Controller ให้เหมาะกับ workload

#### บทที่ 6: Networking และ Services

✅ Service Types: ClusterIP, NodePort, LoadBalancer  
✅ Headless Service  
✅ Service Discovery

#### บทที่ 7: Storage

✅ Volume Types: emptyDir, hostPath, PV/PVC  
✅ PersistentVolume และ PersistentVolumeClaim  
✅ StorageClass (Dynamic Provisioning)

#### บทที่ 8: Configuration

✅ ConfigMap สำหรับ configuration  
✅ Secret สำหรับข้อมูลลับ  
✅ ใช้ใน Pod ผ่าน Environment Variables หรือ Volume Mount

#### บทที่ 9: Hands-on Workshop

✅ สร้าง Web Application แบบครบวงจร  
✅ ใช้ Deployment, StatefulSet, Services, ConfigMap, Secret, PVC  
✅ ทดสอบ Scaling, Rolling Update, Self-healing, Persistent Data

## 🚀 ก้าวต่อไป

หลังจากจบ Workshop นี้ คุณสามารถเรียนรู้เพิ่มเติม:

### 🎯 ระดับกลาง (Intermediate)

- **Ingress Controller** - Routing และ Load Balancing ขั้นสูง
- **Helm** - Package Manager สำหรับ Kubernetes
- **Horizontal Pod Autoscaler (HPA)** - Auto-scaling ตาม CPU/Memory
- **RBAC** - Role-Based Access Control
- **Network Policies** - จำกัดการสื่อสารระหว่าง Pods
- **Resource Quotas** - จำกัด resource ใน Namespace
- **Init Containers** - Container ที่รันก่อน main container
- **Jobs และ CronJobs** - Batch processing

### 🔥 ระดับสูง (Advanced)

- **Custom Resource Definitions (CRDs)** - สร้าง Resource ใหม่
- **Operators** - Automation ขั้นสูง
- **Service Mesh** (Istio, Linkerd) - Advanced networking
- **GitOps** (ArgoCD, Flux) - CI/CD สำหรับ Kubernetes
- **Monitoring** (Prometheus, Grafana) - ตรวจสอบระบบ
- **Logging** (ELK Stack, Loki) - Log management
- **Security** - Pod Security Standards, OPA
- **Multi-cluster Management**

### 📖 แหล่งเรียนรู้เพิ่มเติม

#### Official Documentation

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)

#### Online Courses

- [Kubernetes Certified Application Developer (CKAD)](https://www.cncf.io/certification/ckad/)
- [Kubernetes Certified Administrator (CKA)](https://www.cncf.io/certification/cka/)
- [Kubernetes on Udemy](https://www.udemy.com/topic/kubernetes/)

#### Practice Platforms

- [Katacoda Kubernetes Scenarios](https://www.katacoda.com/courses/kubernetes)
- [Play with Kubernetes](https://labs.play-with-k8s.com/)
- [KillerCoda](https://killercoda.com/kubernetes)

#### Books

- "Kubernetes: Up and Running" by Kelsey Hightower
- "Kubernetes in Action" by Marko Lukša
- "The Kubernetes Book" by Nigel Poulton

#### Community

- [Kubernetes Slack](https://slack.kubernetes.io/)
- [CNCF YouTube Channel](https://www.youtube.com/c/cloudnativefdn)
- [r/kubernetes on Reddit](https://www.reddit.com/r/kubernetes/)

## 💡 Best Practices สรุป

### 📝 YAML Manifests

✅ ใช้ YAML สำหรับทุกอย่าง (Infrastructure as Code)  
✅ เก็บใน Git repository  
✅ ใช้ meaningful names และ labels  
✅ แยก manifest ตาม environment (dev, staging, prod)

### 🔒 Security

✅ ใช้ Secret สำหรับข้อมูลลับ  
✅ ไม่ commit Secrets เข้า Git  
✅ ใช้ RBAC จำกัดการเข้าถึง  
✅ ใช้ Network Policies  
✅ Scan images สำหรับ vulnerabilities

### 💻 Resources

✅ กำหนด requests และ limits เสมอ  
✅ ใช้ Health Probes (liveness และ readiness)  
✅ ใช้ Resource Quotas ใน Namespace

### 📦 Storage

✅ ใช้ PV/PVC สำหรับ persistent data  
✅ ตั้ง reclaimPolicy: Retain สำหรับข้อมูลสำคัญ  
✅ Backup data เป็นประจำ

### 🚀 Deployment

✅ ใช้ Deployment แทน Pods โดยตรง  
✅ กำหนด replicas อย่างน้อย 2  
✅ ใช้ Rolling Update strategy  
✅ Test ใน dev/staging ก่อน deploy prod

### 📊 Monitoring

✅ Setup logging และ monitoring  
✅ ติดตาม metrics (CPU, Memory, Network)  
✅ Setup alerts สำหรับเหตุการณ์สำคัญ

## 🎉 ขอบคุณและขอให้โชคดี!

ขอบคุณที่เรียนจบ Kubernetes Workshop! 🙏

หวังว่า Workshop นี้จะเป็นประโยชน์และเป็นจุดเริ่มต้นที่ดีในการเรียนรู้ Kubernetes

**Keep Learning! Keep Building! 🚀**

---

### 📞 ติดต่อและแชร์ประสบการณ์

ถ้ามีคำถามหรืออยากแชร์โปรเจคที่ทำด้วย Kubernetes:

- สร้าง Issue/Discussion ใน Repository นี้
- แชร์ใน Kubernetes Community
- ติดตาม Kubernetes Blog และ Updates

**Happy Kuberneting! ⎈**

---

[กลับไปหน้าแรก](./README.md) 🏠
