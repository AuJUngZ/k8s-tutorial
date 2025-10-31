# 🎓 บทที่ 9: Hands-on Workshop - สร้าง Web Application

ในบทนี้เราจะนำทุกอย่างที่เรียนมารวมกัน สร้าง Web Application แบบครบวงจร!

## 🎯 โปรเจค: Simple Blog Application

เราจะสร้างระบบ Blog ประกอบด้วย:

- 🌐 **Frontend**: Nginx serving static HTML
- 🗄️ **Database**: MySQL
- ⚙️ **ConfigMap**: App configuration
- 🔐 **Secret**: Database credentials
- 💾 **PersistentVolume**: Database storage
- 🌍 **Services**: ClusterIP (DB) และ NodePort (Frontend)

## 📋 Architecture

```
┌─────────────────────────────────────────┐
│          Browser (localhost:30080)       │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│    Service (NodePort)                    │
│    frontend-service:30080               │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│    Deployment (3 replicas)              │
│    frontend                             │
│    ├─ nginx:1.27-alpine                │
│    ├─ ConfigMap (app config)           │
│    └─ Secret (db credentials)          │
└─────────────────────────────────────────┘
                │
                │ connects to
                ▼
┌─────────────────────────────────────────┐
│    Service (ClusterIP)                  │
│    mysql-service                        │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│    StatefulSet (1 replica)              │
│    mysql                                │
│    ├─ mysql:8.0                        │
│    ├─ Secret (root password)           │
│    └─ PVC (10Gi)                       │
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│    PersistentVolumeClaim                │
│    mysql-pvc (10Gi)                     │
└─────────────────────────────────────────┘
```

## 📁 โครงสร้างไฟล์

สร้าง directory สำหรับโปรเจค:

```bash
mkdir blog-app
cd blog-app
```

เราจะสร้างไฟล์ทั้งหมด 5 ไฟล์:

```
blog-app/
├── 01-namespace.yaml
├── 02-mysql-secret.yaml
├── 03-mysql-storage.yaml
├── 04-mysql.yaml
├── 05-frontend.yaml
└── index.html
```

## 🚀 Step 1: สร้าง Namespace

สร้างไฟล์ `01-namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: blog-app
  labels:
    name: blog-app
    environment: production
```

**Apply:**

```bash
kubectl apply -f 01-namespace.yaml
```

**ตรวจสอบ:**

```bash
kubectl get namespace blog-app
```

**ตั้งค่า namespace เป็น default:**

```bash
kubectl config set-context --current --namespace=blog-app
```

## 🔐 Step 2: สร้าง Database Secret

สร้างไฟล์ `02-mysql-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: blog-app
type: Opaque
stringData:
  # MySQL Root Password
  MYSQL_ROOT_PASSWORD: "RootPass123!"

  # MySQL Database
  MYSQL_DATABASE: "blogdb"

  # MySQL User
  MYSQL_USER: "bloguser"

  # MySQL Password
  MYSQL_PASSWORD: "BlogPass123!"

  # Connection String for Frontend
  DB_CONNECTION_STRING: "mysql://bloguser:BlogPass123!@mysql-service:3306/blogdb"
```

**Apply:**

```bash
kubectl apply -f 02-mysql-secret.yaml
```

**ตรวจสอบ:**

```bash
kubectl get secret mysql-secret -n blog-app
```

## 💾 Step 3: สร้าง Storage สำหรับ MySQL

สร้างไฟล์ `03-mysql-storage.yaml`:

```yaml
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: blog-app
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  # ใช้ default StorageClass (hostpath ใน Docker Desktop)
```

**Apply:**

```bash
kubectl apply -f 03-mysql-storage.yaml
```

**ตรวจสอบ:**

```bash
kubectl get pvc -n blog-app
```

**ผลลัพธ์:**

```
NAME        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
mysql-pvc   Bound    pvc-abc123-def456-ghi789                  10Gi       RWO            hostpath       10s
```

## 🗄️ Step 4: Deploy MySQL Database

สร้างไฟล์ `04-mysql.yaml`:

```yaml
# Service สำหรับ MySQL (ClusterIP)
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
  namespace: blog-app
  labels:
    app: mysql
spec:
  type: ClusterIP
  ports:
    - port: 3306
      targetPort: 3306
      protocol: TCP
      name: mysql
  selector:
    app: mysql
---
# StatefulSet สำหรับ MySQL
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: blog-app
spec:
  serviceName: mysql-service
  replicas: 1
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
              name: mysql

          # Environment Variables จาก Secret
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_ROOT_PASSWORD
            - name: MYSQL_DATABASE
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_DATABASE
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_USER
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_PASSWORD

          # Volume Mount
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql

          # Resource Limits
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"

          # Liveness Probe
          livenessProbe:
            exec:
              command:
                - mysqladmin
                - ping
                - -h
                - localhost
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5

          # Readiness Probe
          readinessProbe:
            exec:
              command:
                - mysqladmin
                - ping
                - -h
                - localhost
            initialDelaySeconds: 5
            periodSeconds: 5

      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pvc
```

**Apply:**

```bash
kubectl apply -f 04-mysql.yaml
```

**ตรวจสอบ:**

```bash
kubectl get statefulset mysql -n blog-app
kubectl get pod -l app=mysql -n blog-app
kubectl get service mysql-service -n blog-app
```

**รอให้ MySQL พร้อม:**

```bash
kubectl wait --for=condition=ready pod -l app=mysql -n blog-app --timeout=120s
```

**ทดสอบเชื่อมต่อ MySQL:**

```bash
kubectl exec -it mysql-0 -n blog-app -- mysql -u bloguser -pBlogPass123! -e "SHOW DATABASES;"
```

**ผลลัพธ์:**

```
+--------------------+
| Database           |
+--------------------+
| blogdb             |
| information_schema |
| performance_schema |
+--------------------+
```

## 🌐 Step 5: สร้าง HTML สำหรับ Frontend

สร้างไฟล์ `index.html`:

```html
<!DOCTYPE html>
<html lang="th">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Blog - Kubernetes Workshop</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
      }

      .container {
        background: white;
        border-radius: 20px;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        padding: 40px;
        max-width: 800px;
        width: 100%;
      }

      h1 {
        color: #667eea;
        margin-bottom: 10px;
        font-size: 2.5em;
      }

      .subtitle {
        color: #666;
        margin-bottom: 30px;
        font-size: 1.2em;
      }

      .info-box {
        background: #f8f9fa;
        border-left: 4px solid #667eea;
        padding: 20px;
        margin: 20px 0;
        border-radius: 5px;
      }

      .info-box h2 {
        color: #667eea;
        margin-bottom: 10px;
        font-size: 1.3em;
      }

      .info-box p {
        color: #555;
        line-height: 1.6;
        margin: 5px 0;
      }

      .status {
        display: inline-block;
        background: #28a745;
        color: white;
        padding: 5px 15px;
        border-radius: 20px;
        font-size: 0.9em;
        margin-top: 10px;
      }

      .features {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 20px;
        margin-top: 30px;
      }

      .feature {
        background: #667eea;
        color: white;
        padding: 20px;
        border-radius: 10px;
        text-align: center;
      }

      .feature h3 {
        margin-bottom: 10px;
        font-size: 2em;
      }

      .feature p {
        font-size: 0.9em;
      }

      .footer {
        text-align: center;
        margin-top: 30px;
        color: #888;
        font-size: 0.9em;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>🚀 My Blog Application</h1>
      <p class="subtitle">Powered by Kubernetes</p>

      <div class="info-box">
        <h2>✅ Application Status</h2>
        <p><strong>Frontend:</strong> Nginx 1.27 Alpine</p>
        <p><strong>Database:</strong> MySQL 8.0</p>
        <p><strong>Namespace:</strong> blog-app</p>
        <span class="status">🟢 Running</span>
      </div>

      <div class="info-box">
        <h2>📦 Kubernetes Resources</h2>
        <p>✓ Namespace</p>
        <p>✓ ConfigMap</p>
        <p>✓ Secret</p>
        <p>✓ PersistentVolumeClaim (10Gi)</p>
        <p>✓ StatefulSet (MySQL)</p>
        <p>✓ Deployment (Frontend - 3 replicas)</p>
        <p>✓ Service - ClusterIP (MySQL)</p>
        <p>✓ Service - NodePort (Frontend)</p>
      </div>

      <div class="features">
        <div class="feature">
          <h3>🐳</h3>
          <p>Containerized</p>
        </div>
        <div class="feature">
          <h3>🔄</h3>
          <p>Auto Scaling</p>
        </div>
        <div class="feature">
          <h3>💚</h3>
          <p>Self Healing</p>
        </div>
        <div class="feature">
          <h3>🔐</h3>
          <p>Secure</p>
        </div>
      </div>

      <div class="footer">
        <p>🎓 Kubernetes Workshop - Beginner Level</p>
        <p>Made with ❤️ using Kubernetes</p>
      </div>
    </div>

    <script>
      // Display pod hostname
      fetch("/hostname")
        .then((response) => response.text())
        .catch(() => console.log("Hostname endpoint not available"));
    </script>
  </body>
</html>
```

## 📤 Step 6: สร้าง ConfigMap จาก HTML

```bash
kubectl create configmap frontend-html --from-file=index.html -n blog-app
```

**ตรวจสอบ:**

```bash
kubectl get configmap frontend-html -n blog-app
kubectl describe configmap frontend-html -n blog-app
```

## 🎨 Step 7: Deploy Frontend

สร้างไฟล์ `05-frontend.yaml`:

```yaml
# ConfigMap สำหรับ App Config
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
  namespace: blog-app
data:
  APP_NAME: "My Blog Application"
  APP_VERSION: "1.0.0"
  APP_ENV: "production"
  DATABASE_HOST: "mysql-service"
  DATABASE_PORT: "3306"
  DATABASE_NAME: "blogdb"
---
# Service สำหรับ Frontend (NodePort)
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: blog-app
  labels:
    app: frontend
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
      protocol: TCP
      name: http
  selector:
    app: frontend
---
# Deployment สำหรับ Frontend
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: blog-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
              name: http

          # Environment Variables จาก ConfigMap
          envFrom:
            - configMapRef:
                name: frontend-config

          # Environment Variables จาก Secret
          env:
            - name: DATABASE_USER
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_USER
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_PASSWORD
            - name: DB_CONNECTION_STRING
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: DB_CONNECTION_STRING

          # Volume Mounts
          volumeMounts:
            - name: html
              mountPath: /usr/share/nginx/html

          # Resource Limits
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "200m"

          # Liveness Probe
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10

          # Readiness Probe
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5

      volumes:
        - name: html
          configMap:
            name: frontend-html
```

**Apply:**

```bash
kubectl apply -f 05-frontend.yaml
```

**ตรวจสอบ:**

```bash
kubectl get deployment frontend -n blog-app
kubectl get pod -l app=frontend -n blog-app
kubectl get service frontend-service -n blog-app
```

## 🎉 Step 8: ทดสอบ Application

### ตรวจสอบ Pods ทั้งหมด

```bash
kubectl get pods -n blog-app
```

**ผลลัพธ์:**

```
NAME                        READY   STATUS    RESTARTS   AGE
frontend-5d4f6c7b9d-8xkqm   1/1     Running   0          2m
frontend-5d4f6c7b9d-hmwzx   1/1     Running   0          2m
frontend-5d4f6c7b9d-vnr2l   1/1     Running   0          2m
mysql-0                     1/1     Running   0          5m
```

### ตรวจสอบ Services

```bash
kubectl get service -n blog-app
```

**ผลลัพธ์:**

```
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
frontend-service   NodePort    10.96.100.50    <none>        80:30080/TCP   3m
mysql-service      ClusterIP   10.96.100.100   <none>        3306/TCP       6m
```

### เปิด Browser

```
http://localhost:30080
```

คุณจะเห็นหน้าเว็บ Blog Application ที่สวยงาม! 🎨

### ทดสอบ Load Balancing

เปิดหลาย Browser tabs แล้ว refresh หลายๆ ครั้ง

คำสั่งดู Logs:

```bash
# ดู logs ของ frontend pods ทั้งหมด
kubectl logs -l app=frontend -n blog-app --tail=10 -f
```

คุณจะเห็น request ถูก load balance ไปยัง Pods ต่างๆ

## 🔄 Step 9: ทดสอบ Scaling

### Scale Frontend

```bash
kubectl scale deployment frontend --replicas=5 -n blog-app
```

**ตรวจสอบ:**

```bash
kubectl get pods -l app=frontend -n blog-app
```

จะเห็น Pods เพิ่มขึ้นเป็น 5 ตัว

### Scale Down

```bash
kubectl scale deployment frontend --replicas=2 -n blog-app
```

## 🔄 Step 10: ทดสอบ Rolling Update

### Update Image

```bash
kubectl set image deployment/frontend nginx=nginx:1.27.1-alpine -n blog-app
```

**ดู Rollout Status:**

```bash
kubectl rollout status deployment/frontend -n blog-app
```

**ดู History:**

```bash
kubectl rollout history deployment/frontend -n blog-app
```

### Rollback

```bash
kubectl rollout undo deployment/frontend -n blog-app
```

## 🩺 Step 11: ทดสอบ Self-healing

### ลบ Pod

```bash
# ดู Pods
kubectl get pods -l app=frontend -n blog-app

# ลบ Pod 1 ตัว
kubectl delete pod <pod-name> -n blog-app

# ดูอีกครั้ง - Pod ใหม่ถูกสร้างทันที!
kubectl get pods -l app=frontend -n blog-app
```

### ทดสอบ Liveness Probe

```bash
# Exec เข้า Pod
kubectl exec -it <frontend-pod-name> -n blog-app -- sh

# ลบไฟล์ index.html (ทำให้ health check fail)
rm /usr/share/nginx/html/index.html

# Exit
exit

# ดู Pod - จะถูก restart อัตโนมัติ
kubectl get pods -l app=frontend -n blog-app -w
```

## 📊 Step 12: ตรวจสอบ Resources

### ดูทุก Resources

```bash
kubectl get all -n blog-app
```

### ดู Events

```bash
kubectl get events -n blog-app --sort-by='.lastTimestamp'
```

### ดู Resource Usage

```bash
kubectl top pods -n blog-app
```

(ถ้าไม่ได้ต้องเปิด metrics-server)

### ดูรายละเอียด Deployment

```bash
kubectl describe deployment frontend -n blog-app
```

### ดูรายละเอียด StatefulSet

```bash
kubectl describe statefulset mysql -n blog-app
```

## 💾 Step 13: ทดสอบ Persistent Data

### สร้างข้อมูลใน Database

```bash
kubectl exec -it mysql-0 -n blog-app -- mysql -u bloguser -pBlogPass123! blogdb
```

**SQL Commands:**

```sql
-- สร้างตาราง
CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert ข้อมูล
INSERT INTO posts (title, content) VALUES
('First Post', 'Welcome to my blog!'),
('Kubernetes is Awesome', 'I love Kubernetes!'),
('Learning Docker', 'Containers are cool!');

-- ดูข้อมูล
SELECT * FROM posts;

-- Exit
EXIT;
```

### ลบ MySQL Pod

```bash
kubectl delete pod mysql-0 -n blog-app
```

**รอให้ Pod ถูกสร้างใหม่:**

```bash
kubectl wait --for=condition=ready pod mysql-0 -n blog-app --timeout=120s
```

### ตรวจสอบว่าข้อมูลยังอยู่

```bash
kubectl exec -it mysql-0 -n blog-app -- mysql -u bloguser -pBlogPass123! -e "SELECT * FROM blogdb.posts;"
```

**ผลลัพธ์:**

```
+----+-----------------------+-------------------------+---------------------+
| id | title                 | content                 | created_at          |
+----+-----------------------+-------------------------+---------------------+
|  1 | First Post            | Welcome to my blog!     | 2024-10-31 10:00:00 |
|  2 | Kubernetes is Awesome | I love Kubernetes!      | 2024-10-31 10:00:01 |
|  3 | Learning Docker       | Containers are cool!    | 2024-10-31 10:00:02 |
+----+-----------------------+-------------------------+---------------------+
```

✅ ข้อมูลยังคงอยู่! (เพราะใช้ PersistentVolume)

## 🔍 Step 14: ทดสอบ Service Discovery

### สร้าง Test Pod

```bash
kubectl run test-pod --image=busybox:1.28 --restart=Never -n blog-app -- sleep 3600
```

### ทดสอบเข้าถึง Services

```bash
# ทดสอบ DNS
kubectl exec test-pod -n blog-app -- nslookup mysql-service
kubectl exec test-pod -n blog-app -- nslookup frontend-service

# ทดสอบเชื่อมต่อ MySQL
kubectl exec test-pod -n blog-app -- nc -zv mysql-service 3306

# ทดสอบเชื่อมต่อ Frontend
kubectl exec test-pod -n blog-app -- wget -O- http://frontend-service
```

## 📚 Step 15: Export Configuration

### Export ทุก Resources

```bash
# Export Deployment
kubectl get deployment frontend -n blog-app -o yaml > frontend-deployment-backup.yaml

# Export StatefulSet
kubectl get statefulset mysql -n blog-app -o yaml > mysql-statefulset-backup.yaml

# Export Services
kubectl get service -n blog-app -o yaml > services-backup.yaml

# Export ConfigMaps
kubectl get configmap -n blog-app -o yaml > configmaps-backup.yaml

# Export Secrets (⚠️ ระวัง!)
kubectl get secret -n blog-app -o yaml > secrets-backup.yaml
```

## 🗑️ Step 16: Clean Up

### วิธีที่ 1: ลบทีละไฟล์

```bash
kubectl delete -f 05-frontend.yaml
kubectl delete -f 04-mysql.yaml
kubectl delete -f 03-mysql-storage.yaml
kubectl delete -f 02-mysql-secret.yaml
kubectl delete configmap frontend-html -n blog-app
kubectl delete -f 01-namespace.yaml
```

### วิธีที่ 2: ลบ Namespace (ลบทุกอย่าง)

```bash
kubectl delete namespace blog-app
```

⚠️ **สำคัญ:** PVC อาจยังอยู่ ตรวจสอบด้วย:

```bash
kubectl get pvc --all-namespaces
```

ถ้ายังมีให้ลบ:

```bash
kubectl delete pvc mysql-pvc -n blog-app
```

### เปลี่ยน namespace กลับไป default

```bash
kubectl config set-context --current --namespace=default
```

## 🎯 สรุป Workshop

ยินดีด้วย! 🎉 คุณได้สร้าง Web Application บน Kubernetes สำเร็จแล้ว!

### สิ่งที่เราได้ทำ:

✅ สร้าง Namespace สำหรับ Application  
✅ ใช้ Secret เก็บ Database credentials  
✅ ใช้ PersistentVolumeClaim เก็บข้อมูล MySQL  
✅ Deploy MySQL ด้วย StatefulSet  
✅ ใช้ ConfigMap เก็บ HTML และ Configuration  
✅ Deploy Frontend ด้วย Deployment (3 replicas)  
✅ ใช้ Services (ClusterIP และ NodePort)  
✅ ทดสอบ Scaling, Rolling Update, Rollback  
✅ ทดสอบ Self-healing  
✅ ทดสอบ Persistent Data  
✅ ทดสอบ Service Discovery

### Kubernetes Resources ที่ใช้:

- ✅ Namespace
- ✅ ConfigMap (2 ชิ้น)
- ✅ Secret (1 ชิ้น)
- ✅ PersistentVolumeClaim (1 ชิ้น)
- ✅ StatefulSet (MySQL)
- ✅ Deployment (Frontend)
- ✅ Service - ClusterIP (MySQL)
- ✅ Service - NodePort (Frontend)
- ✅ Pods (4 ตัว - 3 Frontend + 1 MySQL)

## 💡 ความรู้เพิ่มเติม

### การ Monitor Application

```bash
# ดู logs แบบ real-time
kubectl logs -f <pod-name> -n blog-app

# ดู logs ของทุก Pods
kubectl logs -l app=frontend -n blog-app --tail=50

# ดู events
kubectl get events -n blog-app --watch
```

### การ Debug

```bash
# Exec เข้า Pod
kubectl exec -it <pod-name> -n blog-app -- sh

# Port Forward
kubectl port-forward service/mysql-service 3306:3306 -n blog-app
# แล้วเชื่อมต่อด้วย MySQL client จากเครื่องเรา

# ดู logs ของ container ที่ crash
kubectl logs <pod-name> --previous -n blog-app
```

## 📝 แบบฝึกหัดเพิ่มเติม

ลองทำดูเอง! 💪

1. เพิ่ม Nginx Configuration ใน ConfigMap
2. เพิ่ม Health Check endpoint
3. เพิ่ม Resource Limits/Requests
4. ลอง Scale Frontend เป็น 10 replicas
5. ลอง Update MySQL เป็น version ใหม่
6. เพิ่ม Labels และใช้ Selectors ต่างๆ
7. สร้าง Service แบบ LoadBalancer (ถ้าอยู่บน Cloud)

---

**ถัดไป:** [บทที่ 10: Clean-up](./10-cleanup.md) 🧹
