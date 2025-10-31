# ⚙️ บทที่ 8: Configuration Management

## 📖 ปัญหาของ Hardcoded Configuration

```
❌ ปัญหา:
   - Configuration ฝังอยู่ใน Container Image
   - ต้อง rebuild image ทุกครั้งที่แก้ config
   - ไม่สามารถใช้ image เดียวกันใน env ต่างๆ ได้
   - Password/Secret อยู่ใน image (ไม่ปลอดภัย)

✅ แก้ปัญหาด้วย ConfigMap และ Secret:
   - แยก configuration ออกจาก image
   - เปลี่ยน config ได้โดยไม่ต้อง rebuild
   - ใช้ image เดียวกันใน Dev, Staging, Production
   - เก็บ sensitive data แบบปลอดภัย
```

## 🔷 ConfigMap

**ConfigMap** ใช้เก็บ configuration data แบบ key-value (non-sensitive)

### ใช้เก็บอะไรได้บ้าง?

- 🔧 Configuration files (nginx.conf, config.yaml)
- 🌍 Environment variables
- 📝 Command-line arguments
- 🔗 API endpoints
- 🎨 Application settings

## 🚀 สร้าง ConfigMap

### วิธีที่ 1: จากค่าคงที่ (Literal)

```bash
kubectl create configmap app-config \
  --from-literal=APP_NAME="My Web App" \
  --from-literal=APP_ENV="production" \
  --from-literal=LOG_LEVEL="info"
```

**ตรวจสอบ:**

```bash
kubectl get configmap app-config
```

**ดูรายละเอียด:**

```bash
kubectl describe configmap app-config
```

**ผลลัพธ์:**

```
Name:         app-config
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
APP_ENV:
----
production
APP_NAME:
----
My Web App
LOG_LEVEL:
----
info
```

### วิธีที่ 2: จากไฟล์

สร้างไฟล์ `app.properties`:

```properties
database.host=mysql.default.svc.cluster.local
database.port=3306
database.name=myapp
cache.enabled=true
cache.ttl=3600
```

สร้าง ConfigMap:

```bash
kubectl create configmap app-config --from-file=app.properties
```

**ตรวจสอบ:**

```bash
kubectl get configmap app-config -o yaml
```

**ผลลัพธ์:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.properties: |
    database.host=mysql.default.svc.cluster.local
    database.port=3306
    database.name=myapp
    cache.enabled=true
    cache.ttl=3600
```

### วิธีที่ 3: จาก Directory

สร้าง directory:

```bash
mkdir config
echo "production" > config/environment
echo "info" > config/log-level
echo "3600" > config/session-timeout
```

สร้าง ConfigMap:

```bash
kubectl create configmap app-config --from-file=config/
```

**ผลลัพธ์:**

```yaml
data:
  environment: production
  log-level: info
  session-timeout: "3600"
```

### วิธีที่ 4: จาก YAML Manifest

```yaml
# app-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_NAME: "My Web App"
  APP_ENV: "production"
  LOG_LEVEL: "info"
  DATABASE_HOST: "mysql.default.svc.cluster.local"
  DATABASE_PORT: "3306"

  # สามารถเก็บ multi-line ได้
  nginx.conf: |
    server {
        listen 80;
        server_name localhost;
        
        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
        
        location /api {
            proxy_pass http://backend:8080;
        }
    }
```

**Apply:**

```bash
kubectl apply -f app-configmap.yaml
```

## 📦 ใช้ ConfigMap ใน Pod

### วิธีที่ 1: Environment Variables (ทั้งหมด)

```yaml
# pod-configmap-env.yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
    - name: app
      image: busybox:1.28
      command: ["sh", "-c", "env && sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config # นำ ConfigMap ทั้งหมดมาเป็น env vars
```

**Apply:**

```bash
kubectl apply -f pod-configmap-env.yaml
```

**ตรวจสอบ:**

```bash
kubectl logs webapp
```

**ผลลัพธ์:**

```
APP_NAME=My Web App
APP_ENV=production
LOG_LEVEL=info
DATABASE_HOST=mysql.default.svc.cluster.local
DATABASE_PORT=3306
...
```

### วิธีที่ 2: Environment Variables (เลือกเอา)

```yaml
# pod-configmap-selective.yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
    - name: app
      image: busybox:1.28
      command: ["sh", "-c", "env && sleep 3600"]
      env:
        - name: APPLICATION_NAME # ชื่อ env var ใหม่
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_NAME # key จาก ConfigMap
        - name: ENVIRONMENT
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
```

**Apply:**

```bash
kubectl apply -f pod-configmap-selective.yaml
```

### วิธีที่ 3: Volume Mount (ไฟล์)

```yaml
# pod-configmap-volume.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-config
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf # Mount เฉพาะไฟล์นี้
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```

**Apply:**

```bash
kubectl apply -f pod-configmap-volume.yaml
```

**ตรวจสอบ:**

```bash
kubectl exec nginx-config -- cat /etc/nginx/nginx.conf
```

### วิธีที่ 4: Volume Mount (Directory)

```yaml
# pod-configmap-volume-dir.yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
    - name: app
      image: busybox:1.28
      command: ["sh", "-c", "ls -la /config && cat /config/* && sleep 3600"]
      volumeMounts:
        - name: config-volume
          mountPath: /config # Mount ทั้ง ConfigMap เป็น directory
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```

**Apply:**

```bash
kubectl apply -f pod-configmap-volume-dir.yaml
```

**ตรวจสอบ:**

```bash
kubectl logs webapp
```

จะเห็นไฟล์ทั้งหมดใน ConfigMap

## 🔄 Update ConfigMap

### แก้ไข ConfigMap

```bash
kubectl edit configmap app-config
```

หรือ

```bash
kubectl apply -f app-configmap.yaml    # แก้ไขไฟล์แล้ว apply ใหม่
```

### ⚠️ สำคัญ: Pods ไม่ restart อัตโนมัติ

- **Environment Variables**: ไม่ update (ต้อง restart Pod)
- **Volume Mount**: Update อัตโนมัติ (รอสักครู่)

**Restart Pods:**

```bash
kubectl rollout restart deployment <deployment-name>
```

## 🔐 Secret

**Secret** เหมือน ConfigMap แต่ใช้เก็บข้อมูลลับ (sensitive data)

### ความแตกต่างระหว่าง ConfigMap vs Secret

|                | ConfigMap            | Secret                                     |
| -------------- | -------------------- | ------------------------------------------ |
| **เก็บอะไร**   | Configuration ทั่วไป | ข้อมูลลับ                                  |
| **Encryption** | ไม่มี                | Base64 encoded (แต่ไม่ใช่ encryption จริง) |
| **ขนาด**       | ได้มาก               | จำกัด 1MB                                  |
| **การใช้**     | เหมือนกัน            | เหมือนกัน                                  |

### ⚠️ ข้อควรระวัง

Secret ไม่ได้ encrypt จริงๆ แค่ Base64 encode เท่านั้น!

**ในการใช้งานจริง:**

- ใช้ **External Secret Management** (HashiCorp Vault, AWS Secrets Manager)
- เปิด **Encryption at Rest** ใน etcd
- จำกัด **RBAC** ให้เฉพาะคนที่จำเป็น

### ประเภทของ Secret

| Type                                    | ใช้สำหรับ                   |
| --------------------------------------- | --------------------------- |
| **Opaque**                              | ข้อมูลทั่วไป (default)      |
| **kubernetes.io/dockerconfigjson**      | Docker registry credentials |
| **kubernetes.io/tls**                   | TLS certificate และ key     |
| **kubernetes.io/service-account-token** | Service Account token       |
| **kubernetes.io/basic-auth**            | Basic authentication        |
| **kubernetes.io/ssh-auth**              | SSH credentials             |

## 🚀 สร้าง Secret

### วิธีที่ 1: จากค่าคงที่ (Literal)

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=mypassword123
```

**ตรวจสอบ:**

```bash
kubectl get secret db-secret
```

**ดูรายละเอียด:**

```bash
kubectl describe secret db-secret
```

**ผลลัพธ์:**

```
Name:         db-secret
Namespace:    default
Type:  Opaque

Data
====
password:  13 bytes
username:  5 bytes
```

สังเกต: ไม่แสดงค่าจริง แสดงแค่ขนาด

**ดูค่าจริง (Base64 encoded):**

```bash
kubectl get secret db-secret -o yaml
```

**ผลลัพธ์:**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: bXlwYXNzd29yZDEyMw==
  username: YWRtaW4=
```

**Decode Base64:**

```bash
echo "YWRtaW4=" | base64 --decode
# admin

echo "bXlwYXNzd29yZDEyMw==" | base64 --decode
# mypassword123
```

### วิธีที่ 2: จากไฟล์

```bash
# สร้างไฟล์
echo -n "admin" > username.txt
echo -n "mypassword123" > password.txt

# สร้าง Secret
kubectl create secret generic db-secret \
  --from-file=username=username.txt \
  --from-file=password=password.txt
```

### วิธีที่ 3: จาก YAML Manifest (Encode Base64 เอง)

```bash
# Encode เป็น Base64
echo -n "admin" | base64
# YWRtaW4=

echo -n "mypassword123" | base64
# bXlwYXNzd29yZDEyMw==
```

```yaml
# db-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4= # Base64 encoded
  password: bXlwYXNzd29yZDEyMw== # Base64 encoded
```

**Apply:**

```bash
kubectl apply -f db-secret.yaml
```

### วิธีที่ 4: YAML Manifest (stringData - ไม่ต้อง encode)

```yaml
# db-secret-plain.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData: # ใช้ stringData แทน data (ไม่ต้อง Base64)
  username: admin
  password: mypassword123
```

**Apply:**

```bash
kubectl apply -f db-secret-plain.yaml
```

Kubernetes จะ encode ให้เองอัตโนมัติ

## 📦 ใช้ Secret ใน Pod

### วิธีที่ 1: Environment Variables

```yaml
# pod-secret-env.yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
    - name: app
      image: mysql:8.0
      env:
        - name: MYSQL_USER
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

**Apply:**

```bash
kubectl apply -f pod-secret-env.yaml
```

### วิธีที่ 2: Volume Mount

```yaml
# pod-secret-volume.yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  containers:
    - name: app
      image: busybox:1.28
      command:
        [
          "sh",
          "-c",
          "cat /etc/secrets/username && cat /etc/secrets/password && sleep 3600",
        ]
      volumeMounts:
        - name: secret-volume
          mountPath: /etc/secrets
          readOnly: true # แนะนำให้ mount แบบ read-only
  volumes:
    - name: secret-volume
      secret:
        secretName: db-secret
```

**Apply:**

```bash
kubectl apply -f pod-secret-volume.yaml
```

**ตรวจสอบ:**

```bash
kubectl exec webapp -- ls -la /etc/secrets
kubectl exec webapp -- cat /etc/secrets/username
kubectl exec webapp -- cat /etc/secrets/password
```

## 🔑 Docker Registry Secret

สำหรับ pull private Docker images

### สร้าง Docker Registry Secret

```bash
kubectl create secret docker-registry my-registry-secret \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myusername \
  --docker-password=mypassword \
  --docker-email=myemail@example.com
```

### ใช้ใน Pod

```yaml
# pod-private-image.yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-app
spec:
  containers:
    - name: app
      image: myusername/private-image:latest
  imagePullSecrets:
    - name: my-registry-secret # ใช้ Secret สำหรับ pull image
```

## 🔒 TLS Secret

สำหรับ HTTPS certificates

### สร้าง TLS Secret

```bash
# สร้าง certificate (ตัวอย่าง)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=example.com"

# สร้าง Secret
kubectl create secret tls tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

### ใช้ใน Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
spec:
  tls:
    - hosts:
        - example.com
      secretName: tls-secret # ใช้ TLS Secret
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: webapp
                port:
                  number: 80
```

## 📝 ตัวอย่าง: Deployment + ConfigMap + Secret

```yaml
# complete-example.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_NAME: "My Web App"
  APP_ENV: "production"
  LOG_LEVEL: "info"
  DATABASE_HOST: "mysql"
  DATABASE_PORT: "3306"
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  username: admin
  password: mypassword123
  database: myapp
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
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80

          # Environment Variables จาก ConfigMap
          envFrom:
            - configMapRef:
                name: app-config

          # Environment Variables จาก Secret
          env:
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: username
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
            - name: DB_NAME
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: database

          # Mount ConfigMap เป็นไฟล์
          volumeMounts:
            - name: config-volume
              mountPath: /etc/config

            # Mount Secret เป็นไฟล์
            - name: secret-volume
              mountPath: /etc/secrets
              readOnly: true

      volumes:
        - name: config-volume
          configMap:
            name: app-config
        - name: secret-volume
          secret:
            secretName: db-secret
---
apiVersion: v1
kind: Service
metadata:
  name: webapp
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
  selector:
    app: webapp
```

**Apply:**

```bash
kubectl apply -f complete-example.yaml
```

## 🗑️ ลบ ConfigMap และ Secret

```bash
kubectl delete configmap app-config
kubectl delete secret db-secret
```

⚠️ **สำคัญ:** ถ้า Pods ยังใช้อยู่ Pods จะ error

## 📚 สรุปคำสั่งสำคัญ

### ConfigMap

```bash
# สร้าง
kubectl create configmap <name> --from-literal=key=value
kubectl create configmap <name> --from-file=<file>
kubectl apply -f <configmap.yaml>

# ดู
kubectl get configmap
kubectl describe configmap <name>
kubectl get configmap <name> -o yaml

# แก้ไข
kubectl edit configmap <name>

# ลบ
kubectl delete configmap <name>
```

### Secret

```bash
# สร้าง
kubectl create secret generic <name> --from-literal=key=value
kubectl create secret generic <name> --from-file=<file>
kubectl create secret docker-registry <name> --docker-username=<user> --docker-password=<pass>
kubectl create secret tls <name> --cert=<cert-file> --key=<key-file>
kubectl apply -f <secret.yaml>

# ดู
kubectl get secret
kubectl describe secret <name>
kubectl get secret <name> -o yaml

# Decode
echo "<base64-string>" | base64 --decode

# ลบ
kubectl delete secret <name>
```

## 🎯 สรุปบทที่ 8

✅ **ConfigMap** เก็บ configuration ทั่วไป (non-sensitive)  
✅ **Secret** เก็บข้อมูลลับ (passwords, keys, certificates)  
✅ สร้างได้ 4 วิธี: literal, file, directory, YAML  
✅ ใช้ได้ 2 วิธี: Environment Variables หรือ Volume Mount  
✅ Secret ใช้ Base64 encode (ไม่ใช่ encryption จริง)  
✅ ควรใช้ External Secret Management ใน Production

📝 **Best Practice:**

- แยก configuration ออกจาก image
- ใช้ Secret สำหรับข้อมูลลับเท่านั้น
- Mount Secret แบบ read-only
- ใช้ RBAC จำกัดการเข้าถึง Secret
- ใช้ External Secret Management (Vault, AWS Secrets Manager)
- ไม่ commit Secret เข้า Git (ใช้ .gitignore)
- เปิด Encryption at Rest ใน etcd

---

**ถัดไป:** [บทที่ 9: Hands-on Workshop - สร้าง Web Application](./09-hands-on.md) 🎓
