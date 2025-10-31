# 🎛️ บทที่ 5: ReplicaSet, StatefulSet และ DaemonSet

## 📖 Controllers ใน Kubernetes

**Controllers** คือ components ที่คอยดูแลให้ Current State = Desired State

ในบทนี้เราจะเรียนรู้ 3 Controllers สำคัญ:

| Controller      | ใช้เมื่อไหร่                                        |
| --------------- | --------------------------------------------------- |
| **ReplicaSet**  | จัดการจำนวน Pods (ใช้ผ่าน Deployment)               |
| **StatefulSet** | แอปที่ต้องการ persistent identity (Database, Cache) |
| **DaemonSet**   | รัน 1 Pod ใน Node ทุกตัว (Monitoring, Logging)      |

## 1️⃣ ReplicaSet

### ReplicaSet คืออะไร

**ReplicaSet** ทำหน้าที่รักษาจำนวน Pods ให้ตรงตามที่กำหนด

```
┌──────────────────────────────┐
│        ReplicaSet            │
│  desired replicas: 3         │
└──────────────┬───────────────┘
               │
               │ ดูแล
               ▼
    ┌──────────┬──────────┬──────────┐
    │          │          │          │
    ▼          ▼          ▼          ▼
  Pod 1      Pod 2      Pod 3

  ถ้า Pod ตาย → สร้างใหม่ทันที
  ถ้ามี Pod เกิน → ลบทิ้ง
```

### ⚠️ สำคัญ

**ไม่ควรสร้าง ReplicaSet โดยตรง** - ควรใช้ผ่าน **Deployment** เสมอ

เพราะ:

- Deployment จะสร้าง ReplicaSet ให้อัตโนมัติ
- Deployment มี Rolling Update, Rollback
- ReplicaSet ไม่มี update strategy

### ตัวอย่าง ReplicaSet Manifest (เพื่อการเรียนรู้)

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx
spec:
  replicas: 3 # จำนวน Pods ที่ต้องการ
  selector:
    matchLabels:
      app: nginx # เลือก Pods ที่มี label นี้
  template: # Template สำหรับสร้าง Pod
    metadata:
      labels:
        app: nginx # Label ที่ติดให้ Pod (ต้องตรงกับ selector)
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**Apply:**

```bash
kubectl apply -f nginx-replicaset.yaml
```

### ตรวจสอบ ReplicaSet

```bash
kubectl get replicaset
# หรือ
kubectl get rs
```

**ผลลัพธ์:**

```
NAME               DESIRED   CURRENT   READY   AGE
nginx-replicaset   3         3         3       1m
```

### ทดสอบ Self-healing

ลบ Pod 1 ตัว:

```bash
kubectl get pods -l app=nginx
kubectl delete pod <pod-name>
```

ดู Pods อีกครั้ง:

```bash
kubectl get pods -l app=nginx
```

จะเห็น Pod ใหม่ถูกสร้างขึ้นทันที! ✨

### Scale ReplicaSet

```bash
kubectl scale replicaset nginx-replicaset --replicas=5
```

### ลบ ReplicaSet

```bash
kubectl delete replicaset nginx-replicaset
```

Pods ทั้งหมดจะถูกลบด้วย

## 2️⃣ StatefulSet

### StatefulSet คืออะไร

**StatefulSet** ใช้สำหรับแอปพลิเคชันที่ต้องการ:

- ✅ **Persistent Identity** (ชื่อ Pod คงที่)
- ✅ **Stable Network Identity** (DNS name คงที่)
- ✅ **Ordered Deployment** (สร้าง/ลบ Pods ตามลำดับ)
- ✅ **Persistent Storage** (แต่ละ Pod มี Volume ของตัวเอง)

**ตัวอย่าง Use Cases:**

- Databases (MySQL, PostgreSQL, MongoDB)
- Distributed systems (Kafka, Zookeeper, Elasticsearch)
- Stateful applications ที่ต้องการ persistent data

### ความแตกต่างระหว่าง Deployment vs StatefulSet

|                      | Deployment                       | StatefulSet                             |
| -------------------- | -------------------------------- | --------------------------------------- |
| **ชื่อ Pod**         | Random (nginx-deploy-abc123-xyz) | Predictable (nginx-0, nginx-1, nginx-2) |
| **Network Identity** | Random IP                        | Stable DNS name                         |
| **Storage**          | แชร์ Volume เดียวกัน             | แต่ละ Pod มี Volume ของตัวเอง           |
| **Deployment Order** | พร้อมกันทั้งหมด                  | ทีละตัวตามลำดับ (0→1→2→3)               |
| **Scaling**          | สุ่ม Pod ไหนก็ได้                | เริ่มจาก Pod ที่มี index สูงสุด         |
| **Use Case**         | Stateless apps                   | Stateful apps                           |

### ตัวอย่าง StatefulSet

สร้างไฟล์ `nginx-statefulset.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
  labels:
    app: nginx
spec:
  ports:
    - port: 80
      name: web
  clusterIP: None # Headless Service (ไม่มี ClusterIP)
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nginx-sts
spec:
  serviceName: nginx-headless # ชื่อ Headless Service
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
              name: web
          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates: # Template สำหรับสร้าง PVC (แต่ละ Pod จะได้ PVC ของตัวเอง)
    - metadata:
        name: www
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

**Apply:**

```bash
kubectl apply -f nginx-statefulset.yaml
```

### ตรวจสอบ StatefulSet

```bash
kubectl get statefulset
# หรือ
kubectl get sts
```

**ผลลัพธ์:**

```
NAME        READY   AGE
nginx-sts   3/3     2m
```

### ดู Pods

```bash
kubectl get pods -l app=nginx
```

**ผลลัพธ์:**

```
NAME          READY   STATUS    RESTARTS   AGE
nginx-sts-0   1/1     Running   0          2m
nginx-sts-1   1/1     Running   0          2m
nginx-sts-2   1/1     Running   0          2m
```

สังเกต: ชื่อ Pod เป็น `<statefulset-name>-<index>` (0, 1, 2, ...)

### Stable Network Identity

แต่ละ Pod จะมี DNS name แบบนี้:

```
<pod-name>.<headless-service-name>.<namespace>.svc.cluster.local
```

**ตัวอย่าง:**

```
nginx-sts-0.nginx-headless.default.svc.cluster.local
nginx-sts-1.nginx-headless.default.svc.cluster.local
nginx-sts-2.nginx-headless.default.svc.cluster.local
```

### ทดสอบ DNS Resolution

```bash
# สร้าง Pod ทดสอบ
kubectl run test-pod --image=busybox:1.28 --restart=Never -- sleep 3600

# Exec เข้าไป
kubectl exec -it test-pod -- sh

# ทดสอบ DNS
nslookup nginx-sts-0.nginx-headless
nslookup nginx-sts-1.nginx-headless
```

### ดู PersistentVolumeClaims

```bash
kubectl get pvc
```

**ผลลัพธ์:**

```
NAME            STATUS   VOLUME   CAPACITY   ACCESS MODES   AGE
www-nginx-sts-0   Bound    pv-xxx   1Gi        RWO            5m
www-nginx-sts-1   Bound    pv-yyy   1Gi        RWO            5m
www-nginx-sts-2   Bound    pv-zzz   1Gi        RWO            5m
```

แต่ละ Pod มี PVC ของตัวเอง!

### Ordered Deployment

**การสร้าง Pods:**

```
nginx-sts-0 สร้างก่อน
├─ รอให้ Running และ Ready
└─ nginx-sts-1 สร้างถัดไป
   ├─ รอให้ Running และ Ready
   └─ nginx-sts-2 สร้างสุดท้าย
```

**การลบ Pods:**

```
nginx-sts-2 ลบก่อน
├─ รอให้ลบเสร็จ
└─ nginx-sts-1 ลบถัดไป
   ├─ รอให้ลบเสร็จ
   └─ nginx-sts-0 ลบสุดท้าย
```

### Scale StatefulSet

```bash
kubectl scale statefulset nginx-sts --replicas=5
```

จะสร้าง `nginx-sts-3` และ `nginx-sts-4` ตามลำดับ

### Update StatefulSet

```bash
kubectl set image statefulset/nginx-sts nginx=nginx:1.27-alpine
```

**Update Strategy:**

- **RollingUpdate** (default): Update ทีละ Pod จากท้ายมาหน้า (2→1→0)
- **OnDelete**: Update เมื่อ Pod ถูกลบเท่านั้น

### ลบ StatefulSet

```bash
# ลบ StatefulSet แต่เก็บ Pods ไว้
kubectl delete statefulset nginx-sts --cascade=orphan

# ลบ StatefulSet และ Pods
kubectl delete statefulset nginx-sts

# ลบ PVCs (ต้องลบแยก)
kubectl delete pvc -l app=nginx
```

⚠️ **สำคัญ:** PVCs จะไม่ถูกลบอัตโนมัติเมื่อลบ StatefulSet (ป้องกันข้อมูลหาย)

### ตัวอย่างการใช้ StatefulSet กับ MySQL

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
  serviceName: mysql-headless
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
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: "mypassword"
          ports:
            - containerPort: 3306
              name: mysql
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

## 3️⃣ DaemonSet

### DaemonSet คืออะไร

**DaemonSet** รัน **1 Pod ใน Node ทุกตัว** (หรือ Node ที่ตรงเงื่อนไข)

```
┌──────────────────────────────────────────────┐
│           Kubernetes Cluster                  │
│                                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  │   Node 1    │  │   Node 2    │  │   Node 3    │
│  │             │  │             │  │             │
│  │  ┌───────┐  │  │  ┌───────┐  │  │  ┌───────┐  │
│  │  │ Pod A │  │  │  │ Pod A │  │  │  │ Pod A │  │
│  │  │(DS)   │  │  │  │(DS)   │  │  │  │(DS)   │  │
│  │  └───────┘  │  │  └───────┘  │  │  └───────┘  │
│  │             │  │             │  │             │
│  └─────────────┘  └─────────────┘  └─────────────┘
└──────────────────────────────────────────────┘

DaemonSet ทำให้แน่ใจว่าทุก Node มี Pod ชนิดนี้ 1 ตัว
```

**Use Cases:**

- 📊 **Monitoring agents** (Prometheus Node Exporter, Datadog Agent)
- 📝 **Log collectors** (Fluentd, Logstash)
- 🔒 **Security agents**
- 🌐 **Network plugins** (Calico, Flannel)
- 💾 **Storage daemons** (Ceph, GlusterFS)

### ตัวอย่าง DaemonSet

สร้างไฟล์ `fluentd-daemonset.yaml`:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: kube-system # มักรันใน kube-system namespace
  labels:
    app: fluentd
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      containers:
        - name: fluentd
          image: fluent/fluentd:v1.14-1
          resources:
            limits:
              memory: 200Mi
            requests:
              cpu: 100m
              memory: 200Mi
          volumeMounts:
            - name: varlog
              mountPath: /var/log # Mount logs จาก Node
            - name: varlibdockercontainers
              mountPath: /var/lib/docker/containers
              readOnly: true
      volumes:
        - name: varlog
          hostPath: # เข้าถึงไฟล์ใน Node
            path: /var/log
        - name: varlibdockercontainers
          hostPath:
            path: /var/lib/docker/containers
```

**Apply:**

```bash
kubectl apply -f fluentd-daemonset.yaml
```

### ตรวจสอบ DaemonSet

```bash
kubectl get daemonset -n kube-system
# หรือ
kubectl get ds -n kube-system
```

**ผลลัพธ์:**

```
NAME      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
fluentd   1         1         1       1            1           <none>          2m
```

- **DESIRED**: จำนวน Nodes ที่ควรมี Pod
- **CURRENT**: จำนวน Pods ปัจจุบัน
- **READY**: จำนวน Pods ที่พร้อม

### ดู Pods

```bash
kubectl get pods -n kube-system -l app=fluentd -o wide
```

**ผลลัพธ์:**

```
NAME            READY   STATUS    RESTARTS   AGE   NODE
fluentd-abcde   1/1     Running   0          3m    docker-desktop
```

ใน Docker Desktop มี Node เดียว เลยได้ Pod เดียว

### Node Selector (รันเฉพาะ Node ที่ตรงเงื่อนไข)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitoring-agent
spec:
  selector:
    matchLabels:
      app: monitoring
  template:
    metadata:
      labels:
        app: monitoring
    spec:
      nodeSelector: # เลือก Nodes ที่มี label นี้
        role: monitoring
      containers:
        - name: agent
          image: monitoring-agent:latest
```

เฉพาะ Nodes ที่มี label `role=monitoring` จะได้ Pod

### Update DaemonSet

```bash
kubectl set image daemonset/fluentd fluentd=fluent/fluentd:v1.15-1 -n kube-system
```

**Update Strategy:**

- **RollingUpdate** (default): Update ทีละ Pod
- **OnDelete**: Update เมื่อ Pod ถูกลบเท่านั้น

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1 # Update ทีละกี่ Pods
```

### ลบ DaemonSet

```bash
kubectl delete daemonset fluentd -n kube-system
```

Pods ทั้งหมดจะถูกลบด้วย

### ตัวอย่างการใช้ DaemonSet กับ Node Exporter (Prometheus)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true # ใช้ Network ของ Node โดยตรง
      hostPID: true # ใช้ PID namespace ของ Node
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.6.1
          args:
            - --path.procfs=/host/proc
            - --path.sysfs=/host/sys
            - --path.rootfs=/host/root
          ports:
            - containerPort: 9100
              protocol: TCP
          resources:
            limits:
              memory: 200Mi
            requests:
              cpu: 100m
              memory: 100Mi
          volumeMounts:
            - name: proc
              mountPath: /host/proc
              readOnly: true
            - name: sys
              mountPath: /host/sys
              readOnly: true
            - name: root
              mountPath: /host/root
              readOnly: true
      volumes:
        - name: proc
          hostPath:
            path: /proc
        - name: sys
          hostPath:
            path: /sys
        - name: root
          hostPath:
            path: /
```

## 📊 เปรียบเทียบ Controllers ทั้ง 4

|                  | Deployment     | ReplicaSet         | StatefulSet      | DaemonSet         |
| ---------------- | -------------- | ------------------ | ---------------- | ----------------- |
| **จำนวน Pods**   | กำหนดเอง       | กำหนดเอง           | กำหนดเอง         | 1 Pod/Node        |
| **ชื่อ Pod**     | Random         | Random             | Predictable      | Random            |
| **DNS Name**     | Random         | Random             | Stable           | Random            |
| **Storage**      | Shared         | Shared             | Per-Pod          | Shared            |
| **Deploy Order** | Random         | Random             | Sequential       | Random            |
| **Update**       | Rolling        | ❌                 | Rolling/OnDelete | Rolling/OnDelete  |
| **Rollback**     | ✅             | ❌                 | ✅               | ✅                |
| **Use Case**     | Stateless apps | ใช้ผ่าน Deployment | Stateful apps    | Per-node services |

## 📚 สรุปคำสั่งสำคัญ

### ReplicaSet

```bash
kubectl get replicaset
kubectl describe replicaset <name>
kubectl scale replicaset <name> --replicas=<n>
kubectl delete replicaset <name>
```

### StatefulSet

```bash
kubectl get statefulset
kubectl describe statefulset <name>
kubectl scale statefulset <name> --replicas=<n>
kubectl set image statefulset/<name> <container>=<image>
kubectl delete statefulset <name>
kubectl get pvc    # ดู PVCs
```

### DaemonSet

```bash
kubectl get daemonset -n kube-system
kubectl describe daemonset <name> -n kube-system
kubectl set image daemonset/<name> <container>=<image> -n kube-system
kubectl delete daemonset <name> -n kube-system
```

## 🎯 สรุปบทที่ 5

✅ **ReplicaSet** ใช้ผ่าน Deployment (ไม่สร้างโดยตรง)  
✅ **StatefulSet** สำหรับ stateful apps ที่ต้องการ persistent identity และ storage  
✅ **DaemonSet** รัน 1 Pod ใน Node ทุกตัว เหมาะกับ monitoring, logging  
✅ แต่ละ Controller มี use case ที่แตกต่างกัน  
✅ เลือก Controller ให้เหมาะกับ workload

---

**ถัดไป:** [บทที่ 6: Networking และ Services](./06-networking.md) 🌐
