# 🚀 บทที่ 4: Deployments - การจัดการแอปพลิเคชัน

## 📖 Deployment คืออะไร

**Deployment** คือ Controller ที่ใช้จัดการ Pods อย่างอัจฉริยะ โดยอัตโนมัติ

### ทำไมไม่สร้าง Pod โดยตรง?

```
❌ สร้าง Pod โดยตรง:
   - Pod ตายแล้วไม่ restart อัตโนมัติ
   - Scale ทำยาก (ต้องสร้างทีละ Pod)
   - Update version ทำยาก (ต้อง recreate ทุก Pod)
   - ไม่มี history, rollback ทำไม่ได้

✅ ใช้ Deployment:
   - Pod ตายจะสร้างใหม่อัตโนมัติ (self-healing)
   - Scale ง่าย (เพิ่ม/ลด replicas)
   - Update แบบ Rolling Update (ไม่ downtime)
   - Rollback ได้ทันที
   - มี history เก็บไว้
```

### โครงสร้างการทำงาน

```
┌─────────────────────────────────────────────────┐
│              Deployment                          │
│  - desired: 3 replicas                          │
│  - image: nginx:1.27                            │
│  - strategy: RollingUpdate                      │
└──────────────────┬──────────────────────────────┘
                   │
                   │ สร้างและจัดการ
                   ▼
┌─────────────────────────────────────────────────┐
│              ReplicaSet                          │
│  - current: 3 replicas                          │
│  - แน่ใจว่ามี Pod ครบตามจำนวน                   │
└──────────────────┬──────────────────────────────┘
                   │
                   │ สร้าง
                   ▼
         ┌─────────┬─────────┬─────────┐
         │         │         │         │
         ▼         ▼         ▼         ▼
     ┌─────┐   ┌─────┐   ┌─────┐
     │ Pod │   │ Pod │   │ Pod │
     │  1  │   │  2  │   │  3  │
     └─────┘   └─────┘   └─────┘
```

## 🚀 สร้าง Deployment

### วิธีที่ 1: Imperative (สั่งตรงๆ)

```bash
kubectl create deployment nginx-deployment --image=nginx:1.27 --replicas=3
```

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment created
```

**คำอธิบาย:**

- `nginx-deployment`: ชื่อ Deployment
- `--image=nginx:1.27`: Docker image
- `--replicas=3`: จำนวน Pods ที่ต้องการ

### วิธีที่ 2: Dry-run เพื่อสร้าง YAML

```bash
kubectl create deployment nginx-deployment --image=nginx:1.27 --replicas=3 --dry-run=client -o yaml > deployment.yaml
```

### วิธีที่ 3: เขียน YAML Manifest เอง

สร้างไฟล์ `nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1 # API version สำหรับ Deployment
kind: Deployment # ชนิด resource
metadata:
  name: nginx-deployment # ชื่อ Deployment
  labels:
    app: nginx
spec:
  replicas: 3 # จำนวน Pods ที่ต้องการ
  selector: # เลือก Pods ที่จะจัดการ
    matchLabels:
      app: nginx # จัดการ Pods ที่มี label app=nginx
  template: # Template สำหรับสร้าง Pod
    metadata:
      labels:
        app: nginx # Label ที่จะติดให้ Pod (ต้องตรงกับ selector)
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**Apply:**

```bash
kubectl apply -f nginx-deployment.yaml
```

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment created
```

## 🔍 ตรวจสอบ Deployment

### ดูรายการ Deployments

```bash
kubectl get deployments
```

หรือสั้นๆ:

```bash
kubectl get deploy
```

**ผลลัพธ์:**

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           2m
```

**คำอธิบาย:**

- **READY**: `3/3` = Pods พร้อมใช้งาน / จำนวนที่ต้องการ
- **UP-TO-DATE**: จำนวน Pods ที่ update เป็น version ล่าสุดแล้ว
- **AVAILABLE**: จำนวน Pods ที่พร้อมให้บริการ
- **AGE**: อายุของ Deployment

### ดูรายละเอียด

```bash
kubectl describe deployment nginx-deployment
```

**ผลลัพธ์:** (ย่อ)

```
Name:                   nginx-deployment
Namespace:              default
CreationTimestamp:      Thu, 31 Oct 2024 10:00:00 +0700
Labels:                 app=nginx
Selector:               app=nginx
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx
  Containers:
   nginx:
    Image:        nginx:1.27
    Port:         80/TCP
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  2m    deployment-controller  Scaled up replica set nginx-deployment-abc123 to 3
```

### ดู Pods ที่สร้างจาก Deployment

```bash
kubectl get pods -l app=nginx
```

**ผลลัพธ์:**

```
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-5d4f6c7b9d-8xkqm   1/1     Running   0          2m
nginx-deployment-5d4f6c7b9d-hmwzx   1/1     Running   0          2m
nginx-deployment-5d4f6c7b9d-vnr2l   1/1     Running   0          2m
```

สังเกต:

- ชื่อ Pod = `<deployment-name>-<replicaset-hash>-<random>`
- มี 3 Pods ตามที่กำหนด

### ดู ReplicaSet

```bash
kubectl get replicaset
```

หรือ:

```bash
kubectl get rs
```

**ผลลัพธ์:**

```
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-5d4f6c7b9d   3         3         3       2m
```

## 📈 Scaling - เพิ่ม/ลด Pods

### วิธีที่ 1: ใช้คำสั่ง scale

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment scaled
```

**ตรวจสอบ:**

```bash
kubectl get deploy nginx-deployment
```

**ผลลัพธ์:**

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   5/5     5            5           5m
```

```bash
kubectl get pods -l app=nginx
```

จะเห็น Pods เพิ่มขึ้นเป็น 5 ตัว

### Scale Down

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

Kubernetes จะลบ Pods ส่วนเกินออก

### วิธีที่ 2: แก้ไข YAML แล้ว apply ใหม่

แก้ไขไฟล์ `nginx-deployment.yaml`:

```yaml
spec:
  replicas: 4 # เปลี่ยนจาก 3 เป็น 4
```

Apply:

```bash
kubectl apply -f nginx-deployment.yaml
```

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment configured
```

### วิธีที่ 3: Edit แบบ Interactive

```bash
kubectl edit deployment nginx-deployment
```

จะเปิด text editor ให้แก้ไข `replicas`

## 🔄 Update Image (Rolling Update)

### วิธีที่ 1: ใช้คำสั่ง set image

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.27-alpine
```

**คำอธิบาย:**

- `nginx=nginx:1.27-alpine`: `<container-name>=<new-image>`

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment image updated
```

### ตรวจสอบสถานะการ Update (Rollout Status)

```bash
kubectl rollout status deployment/nginx-deployment
```

**ผลลัพธ์:**

```
Waiting for deployment "nginx-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 of 3 updated replicas are available...
deployment "nginx-deployment" successfully rolled out
```

### ดูประวัติการ Update (Rollout History)

```bash
kubectl rollout history deployment/nginx-deployment
```

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

### ดูรายละเอียด Revision

```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```

### บันทึก CHANGE-CAUSE

เพิ่ม annotation เวลา apply:

```bash
kubectl apply -f nginx-deployment.yaml --record
```

หรือ

```bash
kubectl annotate deployment nginx-deployment kubernetes.io/change-cause="Update to nginx:1.27-alpine"
```

## ⏮️ Rollback - ย้อนกลับ Version

### Rollback ไปยัง Revision ก่อนหน้า

```bash
kubectl rollout undo deployment/nginx-deployment
```

**ผลลัพธ์:**

```
deployment.apps/nginx-deployment rolled back
```

**ตรวจสอบ:**

```bash
kubectl rollout status deployment/nginx-deployment
```

### Rollback ไปยัง Revision ที่ระบุ

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

## ⏸️ Pause และ Resume Rollout

### Pause (หยุด Rollout ชั่วคราว)

ใช้เมื่อต้องการ update หลายอย่างพร้อมกัน

```bash
# Pause
kubectl rollout pause deployment/nginx-deployment

# Update หลายอย่าง
kubectl set image deployment/nginx-deployment nginx=nginx:1.27-alpine
kubectl set resources deployment/nginx-deployment -c=nginx --limits=cpu=200m,memory=256Mi

# Resume เพื่อให้ update ทั้งหมดพร้อมกัน
kubectl rollout resume deployment/nginx-deployment
```

## 🎯 Update Strategy

Deployment มี 2 แบบ:

### 1. RollingUpdate (ค่าเริ่มต้น)

Update ทีละน้อย ไม่ downtime

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 2 # ยอมให้ Pods ไม่พร้อมใช้งานได้สูงสุด 2 ตัว (หรือ 20%)
      maxSurge: 2 # สร้าง Pods เพิ่มได้สูงสุด 2 ตัว (หรือ 20%)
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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**คำอธิบาย:**

- **maxUnavailable**: จำนวน Pods ที่ไม่พร้อมใช้งานได้ระหว่าง update
- **maxSurge**: จำนวน Pods ที่สร้างเพิ่มได้ระหว่าง update

**ตัวอย่าง:** มี 10 replicas

- `maxUnavailable: 2` → ระหว่าง update จะมี Pods พร้อมใช้งานอย่างน้อย 8 ตัว
- `maxSurge: 2` → ระหว่าง update จะมี Pods ทั้งหมดได้สูงสุด 12 ตัว

**Workflow:**

```
เริ่มต้น: 10 Pods (version เก่า)
├─ สร้าง 2 Pods version ใหม่ (มี 12 Pods)
├─ รอให้ 2 Pods version ใหม่พร้อม
├─ ลบ 2 Pods version เก่า (เหลือ 10 Pods)
├─ สร้าง 2 Pods version ใหม่อีก (มี 12 Pods)
├─ รอให้พร้อม
└─ ลบ 2 Pods version เก่า... (วนไปเรื่อยๆ จนครบ)
```

### 2. Recreate

ลบ Pods เก่าทั้งหมดก่อน แล้วสร้างใหม่ (มี downtime)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  strategy:
    type: Recreate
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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

**Workflow:**

```
เริ่มต้น: 3 Pods (version เก่า)
├─ ลบ Pods ทั้งหมด (0 Pods) ← มี downtime
└─ สร้าง 3 Pods version ใหม่
```

**เมื่อไหร่ใช้ Recreate:**

- แอปพลิเคชันรัน 2 version พร้อมกันไม่ได้
- ต้องการให้แน่ใจว่า version เก่าปิดหมดก่อน

## 🏷️ Labels และ Selectors

### Deployment Selector

```yaml
spec:
  selector:
    matchLabels: # Deployment จะจัดการ Pods ที่มี labels ตรงกันทั้งหมด
      app: nginx
      tier: frontend
```

### Label Expressions

```yaml
spec:
  selector:
    matchExpressions:
      - key: app
        operator: In # In, NotIn, Exists, DoesNotExist
        values:
          - nginx
          - httpd
      - key: tier
        operator: Exists
```

## 💻 ตัวอย่าง Deployment แบบสมบูรณ์

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web-app
    version: v1
  annotations:
    description: "Web application deployment"
spec:
  replicas: 3
  revisionHistoryLimit: 10 # เก็บ history กี่ revision
  progressDeadlineSeconds: 600 # timeout สำหรับ rollout (10 นาที)
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
        version: v1
    spec:
      containers:
        - name: web
          image: nginx:1.27-alpine
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          env:
            - name: APP_NAME
              value: "My Web App"
            - name: ENVIRONMENT
              value: "production"
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
          livenessProbe: # ตรวจสอบว่า container ยังทำงานอยู่
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe: # ตรวจสอบว่า container พร้อมรับ traffic
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

**Apply:**

```bash
kubectl apply -f web-app-deployment.yaml
```

## 🏥 Health Checks

### Liveness Probe (ตรวจสอบว่า container ยังมีชีวิตอยู่)

ถ้าตรวจสอบไม่ผ่าน → Kubernetes จะ restart container

```yaml
livenessProbe:
  httpGet: # HTTP GET request
    path: /healthz
    port: 8080
  initialDelaySeconds: 30 # รอก่อนเริ่มตรวจสอบ
  periodSeconds: 10 # ตรวจสอบทุกๆ 10 วินาที
  timeoutSeconds: 5 # timeout
  successThreshold: 1 # สำเร็จกี่ครั้งถึงจะถือว่า healthy
  failureThreshold: 3 # ล้มเหลวกี่ครั้งถึงจะ restart
```

**แบบอื่นๆ:**

```yaml
# TCP Socket
livenessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 20

# Exec Command
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

### Readiness Probe (ตรวจสอบว่า container พร้อมรับ traffic)

ถ้าตรวจสอบไม่ผ่าน → Kubernetes จะไม่ส่ง traffic มาที่ Pod

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

**ความแตกต่าง:**

- **Liveness**: ตรวจว่า container ยังทำงานอยู่หรือไม่ (ถ้าไม่ → restart)
- **Readiness**: ตรวจว่า container พร้อมรับ traffic หรือไม่ (ถ้าไม่ → ไม่ส่ง traffic มา)

## 🗑️ ลบ Deployment

### ลบด้วยชื่อ

```bash
kubectl delete deployment nginx-deployment
```

**ผลลัพธ์:**

```
deployment.apps "nginx-deployment" deleted
```

สิ่งที่ถูกลบ:

- Deployment
- ReplicaSet
- Pods ทั้งหมด

### ลบด้วย YAML

```bash
kubectl delete -f nginx-deployment.yaml
```

### ลบแต่เก็บ Pods ไว้ (Orphan)

```bash
kubectl delete deployment nginx-deployment --cascade=orphan
```

Pods จะไม่ถูกลบ (แต่จะไม่มี Deployment จัดการแล้ว)

## 📚 สรุปคำสั่งสำคัญ

| คำสั่ง                                                    | คำอธิบาย                  |
| --------------------------------------------------------- | ------------------------- |
| `kubectl create deployment <name> --image=<image>`        | สร้าง Deployment          |
| `kubectl apply -f <file>`                                 | Apply Deployment จาก YAML |
| `kubectl get deployments`                                 | ดูรายการ Deployments      |
| `kubectl describe deployment <name>`                      | ดูรายละเอียด              |
| `kubectl scale deployment <name> --replicas=<n>`          | Scale Pods                |
| `kubectl set image deployment/<name> <container>=<image>` | Update image              |
| `kubectl rollout status deployment/<name>`                | ดูสถานะ rollout           |
| `kubectl rollout history deployment/<name>`               | ดูประวัติ rollout         |
| `kubectl rollout undo deployment/<name>`                  | Rollback                  |
| `kubectl rollout pause deployment/<name>`                 | Pause rollout             |
| `kubectl rollout resume deployment/<name>`                | Resume rollout            |
| `kubectl delete deployment <name>`                        | ลบ Deployment             |

## 📝 แบบฝึกหัด

### 1. สร้าง Deployment ชื่อ `httpd-deploy` ใช้ image `httpd:2.4` จำนวน 3 replicas

<details>
<summary>คำตอบ</summary>

```bash
kubectl create deployment httpd-deploy --image=httpd:2.4 --replicas=3
```

หรือ

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: httpd
  template:
    metadata:
      labels:
        app: httpd
    spec:
      containers:
        - name: httpd
          image: httpd:2.4
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f httpd-deploy.yaml
```

</details>

### 2. Scale เป็น 5 replicas

<details>
<summary>คำตอบ</summary>

```bash
kubectl scale deployment httpd-deploy --replicas=5
```

</details>

### 3. Update image เป็น `httpd:2.4-alpine`

<details>
<summary>คำตอบ</summary>

```bash
kubectl set image deployment/httpd-deploy httpd=httpd:2.4-alpine
kubectl rollout status deployment/httpd-deploy
```

</details>

### 4. Rollback กลับไปยัง version ก่อนหน้า

<details>
<summary>คำตอบ</summary>

```bash
kubectl rollout undo deployment/httpd-deploy
kubectl rollout status deployment/httpd-deploy
```

</details>

### 5. ลบ Deployment

<details>
<summary>คำตอบ</summary>

```bash
kubectl delete deployment httpd-deploy
```

</details>

## 🎯 สรุปบทที่ 4

✅ Deployment ใช้จัดการ Pods อย่างอัจฉริยะ (self-healing, scaling, rolling update)  
✅ Deployment สร้าง ReplicaSet ซึ่งจะสร้างและดูแล Pods  
✅ Scale ด้วย `kubectl scale` หรือแก้ไข `replicas` ใน YAML  
✅ Update image ด้วย `kubectl set image` แบบ Rolling Update (ไม่ downtime)  
✅ Rollback ได้ทันทีด้วย `kubectl rollout undo`  
✅ ใช้ Liveness และ Readiness Probes เพื่อ health check

📝 **Best Practice:**

- ใช้ Deployment แทนการสร้าง Pod โดยตรง
- กำหนด Resource requests/limits เสมอ
- ใช้ Health Probes (liveness และ readiness)
- เก็บ YAML manifests ใน Git (Infrastructure as Code)

---

**ถัดไป:** [บทที่ 5: ReplicaSet, StatefulSet และ DaemonSet](./05-controllers.md) 🎛️
