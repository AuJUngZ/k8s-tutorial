# 🌐 บทที่ 6: Networking และ Services

## 📖 ทำไมต้องมี Service

### ปัญหาของการเข้าถึง Pods โดยตรง

```
❌ ปัญหา:
   - Pod มี IP address ที่เปลี่ยนแปลงได้ (Pod restart → IP ใหม่)
   - มีหลาย Pods → ต้อง Load Balance เอง
   - Pods อยู่คนละ Node → เข้าถึงยาก
   - ต้องรู้ IP ของ Pod ทุกตัว

✅ Service แก้ปัญหา:
   - ให้ IP และ DNS name คงที่
   - Load Balance อัตโนมัติ
   - Service Discovery (ค้นหา Pods อัตโนมัติ)
   - เปิด Port ให้เข้าถึงจากภายนอก Cluster ได้
```

## 🎯 Service คืออะไร

**Service** คือ abstract layer ที่ให้เข้าถึงชุดของ Pods แบบคงที่

```
┌────────────────────────────────────────┐
│          Service                        │
│  Type: ClusterIP                       │
│  IP: 10.96.100.50                      │
│  Port: 80                              │
│  Selector: app=nginx                   │
└──────────────┬─────────────────────────┘
               │
               │ Load Balance
               ▼
      ┌────────┴────────┬────────┐
      │                 │        │
      ▼                 ▼        ▼
   ┌─────┐          ┌─────┐  ┌─────┐
   │Pod 1│          │Pod 2│  │Pod 3│
   │nginx│          │nginx│  │nginx│
   └─────┘          └─────┘  └─────┘
   10.1.0.10        10.1.0.11 10.1.0.12
```

## 🏷️ Service Types

Kubernetes มี Service 4 ประเภท:

| Type             | คำอธิบาย                                      | Use Case                    |
| ---------------- | --------------------------------------------- | --------------------------- |
| **ClusterIP**    | เข้าถึงได้เฉพาะภายใน Cluster (default)        | Backend services, Databases |
| **NodePort**     | เปิด Port บน Node ทุกตัว ให้เข้าถึงจากภายนอก  | Development, Testing        |
| **LoadBalancer** | สร้าง External Load Balancer (Cloud Provider) | Production apps on Cloud    |
| **ExternalName** | Map ไปยัง DNS name ภายนอก                     | External services           |

## 1️⃣ ClusterIP (Default)

เข้าถึงได้เฉพาะภายใน Cluster

### สร้าง Deployment ก่อน

```yaml
# nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
```

**Apply:**

```bash
kubectl apply -f nginx-deployment.yaml
```

### สร้าง ClusterIP Service

```yaml
# nginx-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP # Default (สามารถไม่ระบุก็ได้)
  selector:
    app: nginx # เลือก Pods ที่มี label app=nginx
  ports:
    - protocol: TCP
      port: 80 # Port ของ Service
      targetPort: 80 # Port ของ Pod
```

**Apply:**

```bash
kubectl apply -f nginx-service.yaml
```

### ตรวจสอบ Service

```bash
kubectl get service
# หรือ
kubectl get svc
```

**ผลลัพธ์:**

```
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP   10d
nginx-service   ClusterIP   10.96.100.50    <none>        80/TCP    1m
```

**คำอธิบาย:**

- **CLUSTER-IP**: IP address ภายใน Cluster (คงที่)
- **PORT(S)**: Port ของ Service
- **EXTERNAL-IP**: ไม่มี (ClusterIP เข้าถึงเฉพาะใน Cluster)

### ดูรายละเอียด

```bash
kubectl describe service nginx-service
```

**ผลลัพธ์:**

```
Name:              nginx-service
Namespace:         default
Labels:            <none>
Selector:          app=nginx
Type:              ClusterIP
IP Family Policy:  SingleStack
IP Families:       IPv4
IP:                10.96.100.50
Port:              <unset>  80/TCP
TargetPort:        80/TCP
Endpoints:         10.1.0.10:80,10.1.0.11:80,10.1.0.12:80
```

**สังเกต Endpoints:** รายการ IP:Port ของ Pods ทั้งหมด

### ทดสอบเข้าถึง Service จากภายใน Cluster

```bash
# สร้าง Pod ทดสอบ
kubectl run test-pod --image=busybox:1.28 --restart=Never -- sleep 3600

# Exec เข้าไป
kubectl exec -it test-pod -- sh

# ทดสอบเข้าถึง Service
wget -O- http://nginx-service
# หรือ
wget -O- http://nginx-service.default.svc.cluster.local
```

**DNS Name Format:**

```
<service-name>.<namespace>.svc.cluster.local
```

**ในกรณีนี้:**

```
nginx-service.default.svc.cluster.local
```

ถ้าอยู่ใน namespace เดียวกัน สามารถใช้แค่ชื่อ Service ได้:

```
http://nginx-service
```

### สร้าง Service ด้วยคำสั่ง (Imperative)

```bash
kubectl expose deployment nginx-deployment --name=nginx-service --port=80 --target-port=80 --type=ClusterIP
```

## 2️⃣ NodePort

เปิด Port บน Node ทุกตัว ให้เข้าถึงจากภายนอก Cluster

```
                    External Traffic
                          │
                          ▼
    ┌─────────────────────────────────────┐
    │     Every Node (30000-32767)        │
    │   Node 1      Node 2      Node 3    │
    │   :30080      :30080      :30080    │
    └───────┬───────────┬──────────┬──────┘
            │           │          │
            │           │          │
            ▼           ▼          ▼
    ┌───────────────────────────────────┐
    │        Service (NodePort)          │
    │        ClusterIP: 10.96.100.50    │
    │        NodePort: 30080            │
    └───────────────┬───────────────────┘
                    │
                    │ Load Balance
                    ▼
         ┌──────────┴──────────┬──────────┐
         │                     │          │
         ▼                     ▼          ▼
      Pod 1                 Pod 2      Pod 3
```

### สร้าง NodePort Service

```yaml
# nginx-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80 # Port ของ Service ภายใน Cluster
      targetPort: 80 # Port ของ Pod
      nodePort: 30080 # Port บน Node (30000-32767) - ถ้าไม่ระบุจะ random
```

**Apply:**

```bash
kubectl apply -f nginx-nodeport.yaml
```

### ตรวจสอบ Service

```bash
kubectl get service nginx-nodeport
```

**ผลลัพธ์:**

```
NAME             TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-nodeport   NodePort   10.96.200.100   <none>        80:30080/TCP   1m
```

**PORT(S) = 80:30080/TCP:**

- `80`: Port ภายใน Cluster (ClusterIP)
- `30080`: Port บน Node (NodePort)

### เข้าถึงจาก Browser

**Docker Desktop:**

```
http://localhost:30080
```

**Minikube:**

```bash
# ดู IP ของ Minikube
minikube ip
# เช่น 192.168.49.2

# เข้าผ่าน Browser
http://192.168.49.2:30080
```

**Cloud / Remote Server:**

```
http://<node-ip>:30080
```

### ดู Endpoints

```bash
kubectl get endpoints nginx-nodeport
```

**ผลลัพธ์:**

```
NAME             ENDPOINTS                                  AGE
nginx-nodeport   10.1.0.10:80,10.1.0.11:80,10.1.0.12:80     2m
```

### สร้าง NodePort Service ด้วยคำสั่ง

```bash
kubectl expose deployment nginx-deployment --name=nginx-nodeport --port=80 --target-port=80 --type=NodePort
```

ถ้าต้องการกำหนด nodePort:

```bash
kubectl expose deployment nginx-deployment --name=nginx-nodeport --port=80 --target-port=80 --type=NodePort --dry-run=client -o yaml > nginx-nodeport.yaml
```

แล้วแก้ไขไฟล์เพื่อเพิ่ม `nodePort: 30080`

## 3️⃣ LoadBalancer

สร้าง External Load Balancer (ต้องใช้บน Cloud Provider เช่น AWS, GCP, Azure)

```
                External Load Balancer
                 (Public IP: x.x.x.x)
                          │
                          │
                          ▼
    ┌─────────────────────────────────────┐
    │        Service (LoadBalancer)       │
    │        ClusterIP: 10.96.100.50     │
    │        NodePort: 31234              │
    └───────────────┬────────────────────┘
                    │
                    │ Load Balance
                    ▼
         ┌──────────┴──────────┬──────────┐
         │                     │          │
         ▼                     ▼          ▼
      Pod 1                 Pod 2      Pod 3
```

### สร้าง LoadBalancer Service

```yaml
# nginx-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

**Apply:**

```bash
kubectl apply -f nginx-loadbalancer.yaml
```

### ตรวจสอบ Service

```bash
kubectl get service nginx-loadbalancer
```

**ผลลัพธ์ (บน Cloud):**

```
NAME                  TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
nginx-loadbalancer    LoadBalancer   10.96.200.200   34.123.45.67    80:31234/TCP   2m
```

**ผลลัพธ์ (Docker Desktop / Minikube):**

```
NAME                  TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-loadbalancer    LoadBalancer   10.96.200.200   <pending>     80:31234/TCP   2m
```

⚠️ **หมายเหตุ:**

- บน **Cloud** จะได้ EXTERNAL-IP (Public IP) จริง
- บน **Docker Desktop / Minikube** จะขึ้น `<pending>` (ใช้ NodePort แทน หรือใช้ `minikube tunnel`)

### เข้าถึงบน Cloud

```bash
curl http://34.123.45.67
```

### เข้าถึงบน Docker Desktop

ใช้ `localhost` แทน:

```
http://localhost
```

หรือ port ที่ NodePort กำหนดให้:

```
http://localhost:31234
```

### เข้าถึงบน Minikube

ใช้ `minikube tunnel` (รันใน Terminal แยก):

```bash
minikube tunnel
```

จากนั้นเข้าผ่าน `localhost`:

```
http://localhost
```

## 4️⃣ Headless Service

**Headless Service** = Service ที่ไม่มี ClusterIP (ใช้เข้าถึง Pod โดยตรง)

### ใช้เมื่อไหร่?

- ต้องการเข้าถึง Pod แต่ละตัวโดยตรง (ไม่ต้องการ Load Balancing)
- ใช้กับ StatefulSet (DNS สำหรับแต่ละ Pod)
- Service Discovery (ค้นหา Pod ทั้งหมด)

### สร้าง Headless Service

```yaml
# nginx-headless.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
spec:
  clusterIP: None # สำคัญ! ตั้งเป็น None
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

**Apply:**

```bash
kubectl apply -f nginx-headless.yaml
```

### ตรวจสอบ

```bash
kubectl get service nginx-headless
```

**ผลลัพธ์:**

```
NAME             TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
nginx-headless   ClusterIP   None         <none>        80/TCP    1m
```

สังเกต: **CLUSTER-IP = None**

### DNS Resolution

```bash
# สร้าง Pod ทดสอบ
kubectl run test-pod --image=busybox:1.28 --restart=Never -- sleep 3600

# Exec เข้าไป
kubectl exec -it test-pod -- sh

# ดู DNS records
nslookup nginx-headless
```

**ผลลัพธ์:**

```
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      nginx-headless
Address 1: 10.1.0.10 nginx-deployment-5d4f6c7b9d-8xkqm.nginx-headless.default.svc.cluster.local
Address 2: 10.1.0.11 nginx-deployment-5d4f6c7b9d-hmwzx.nginx-headless.default.svc.cluster.local
Address 3: 10.1.0.12 nginx-deployment-5d4f6c7b9d-vnr2l.nginx-headless.default.svc.cluster.local
```

DNS จะ return IP ของ Pods ทั้งหมด (ไม่ใช่ IP ของ Service)

### ใช้กับ StatefulSet

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
    - port: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql-headless # ใช้ Headless Service
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
```

**DNS Names:**

```
mysql-0.mysql-headless.default.svc.cluster.local
mysql-1.mysql-headless.default.svc.cluster.local
mysql-2.mysql-headless.default.svc.cluster.local
```

## 🎯 Service Port Mapping

### ตัวอย่างที่ 1: Port เดียวกัน

```yaml
spec:
  ports:
    - port: 80
      targetPort: 80
```

- `port: 80`: Service Port (ใช้เข้าถึง Service)
- `targetPort: 80`: Pod Port (Port ที่ Container เปิดอยู่)

### ตัวอย่างที่ 2: Port ต่างกัน

```yaml
spec:
  ports:
    - port: 8080 # เข้าถึง Service ผ่าน port 8080
      targetPort: 80 # แต่ Pod เปิด port 80
```

**เข้าถึง:**

```bash
curl http://nginx-service:8080
```

### ตัวอย่างที่ 3: Named Port

```yaml
# Deployment
spec:
  template:
    spec:
      containers:
        - name: nginx
          ports:
            - name: http # ตั้งชื่อ port
              containerPort: 80
---
# Service
spec:
  ports:
    - port: 80
      targetPort: http # ใช้ชื่อแทนหมายเลข port
```

**ข้อดี:** ถ้า Pod เปลี่ยน port ก็แก้แค่ Deployment ไม่ต้องแก้ Service

### ตัวอย่างที่ 4: Multi-port Service

```yaml
spec:
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
    - name: https
      protocol: TCP
      port: 443
      targetPort: 443
```

⚠️ **สำคัญ:** ถ้ามีหลาย ports ต้องตั้งชื่อให้ทุก port

## 🏷️ Service Discovery

Kubernetes มี DNS server (CoreDNS) ที่ให้ Service Discovery อัตโนมัติ

### DNS Format

```
<service-name>.<namespace>.svc.cluster.local
```

**ตัวอย่าง:**

```
nginx-service.default.svc.cluster.local
mysql-service.production.svc.cluster.local
api-service.dev.svc.cluster.local
```

### Short Names

ถ้าอยู่ใน **namespace เดียวกัน**:

```
http://nginx-service
```

ถ้าอยู่**คนละ namespace**:

```
http://nginx-service.default
```

**Full name (ใช้ได้ทุกที่):**

```
http://nginx-service.default.svc.cluster.local
```

### Environment Variables

Kubernetes จะสร้าง Environment Variables ให้ Pods อัตโนมัติ:

```bash
kubectl exec test-pod -- env | grep NGINX_SERVICE
```

**ผลลัพธ์:**

```
NGINX_SERVICE_SERVICE_HOST=10.96.100.50
NGINX_SERVICE_SERVICE_PORT=80
NGINX_SERVICE_PORT=tcp://10.96.100.50:80
NGINX_SERVICE_PORT_80_TCP=tcp://10.96.100.50:80
NGINX_SERVICE_PORT_80_TCP_PROTO=tcp
NGINX_SERVICE_PORT_80_TCP_PORT=80
NGINX_SERVICE_PORT_80_TCP_ADDR=10.96.100.50
```

## 📝 ตัวอย่าง: Multi-tier Application

สร้าง Web App + Database

### 1. MySQL Deployment + Service

```yaml
# mysql.yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  ports:
    - port: 3306
  selector:
    app: mysql
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: "mypassword"
            - name: MYSQL_DATABASE
              value: "myapp"
          ports:
            - containerPort: 3306
```

### 2. Web App Deployment + Service

```yaml
# webapp.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 5000
      nodePort: 30080
  selector:
    app: webapp
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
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
          image: myapp:v1
          env:
            - name: DB_HOST
              value: "mysql" # ใช้ชื่อ Service
            - name: DB_PORT
              value: "3306"
            - name: DB_USER
              value: "root"
            - name: DB_PASSWORD
              value: "mypassword"
            - name: DB_NAME
              value: "myapp"
          ports:
            - containerPort: 5000
```

**Apply:**

```bash
kubectl apply -f mysql.yaml
kubectl apply -f webapp.yaml
```

Web App จะเชื่อมต่อ MySQL ผ่าน `mysql:3306` (DNS name)

## 🗑️ ลบ Service

```bash
kubectl delete service nginx-service
kubectl delete service nginx-nodeport
kubectl delete service nginx-loadbalancer
kubectl delete service nginx-headless
```

หรือลบด้วยไฟล์:

```bash
kubectl delete -f nginx-service.yaml
```

⚠️ **หมายเหตุ:** ลบ Service จะไม่ลบ Pods (เพราะ Pods ถูกจัดการโดย Deployment)

## 📚 สรุปคำสั่งสำคัญ

| คำสั่ง                                           | คำอธิบาย                 |
| ------------------------------------------------ | ------------------------ |
| `kubectl expose deployment <name> --type=<type>` | สร้าง Service            |
| `kubectl apply -f <service.yaml>`                | สร้าง Service จาก YAML   |
| `kubectl get services`                           | ดูรายการ Services        |
| `kubectl get svc`                                | ดูรายการ Services (สั้น) |
| `kubectl describe service <name>`                | ดูรายละเอียด Service     |
| `kubectl get endpoints <name>`                   | ดู Endpoints (Pods)      |
| `kubectl delete service <name>`                  | ลบ Service               |

## 🎯 สรุปบทที่ 6

✅ **Service** ให้เข้าถึง Pods แบบคงที่ (stable IP และ DNS)  
✅ **ClusterIP** (default) - เข้าถึงเฉพาะใน Cluster  
✅ **NodePort** - เปิด Port บน Node ให้เข้าถึงจากภายนอก  
✅ **LoadBalancer** - สร้าง External LB (Cloud only)  
✅ **Headless** - เข้าถึง Pod โดยตรง (ไม่มี Load Balancing)  
✅ **Service Discovery** - ใช้ DNS name เชื่อมต่อ Services

📝 **Best Practice:**

- ใช้ ClusterIP สำหรับ Backend Services
- ใช้ NodePort สำหรับ Development
- ใช้ LoadBalancer สำหรับ Production (Cloud)
- ใช้ Headless กับ StatefulSet

---

**ถัดไป:** [บทที่ 7: Storage ใน Kubernetes](./07-storage.md) 💾
