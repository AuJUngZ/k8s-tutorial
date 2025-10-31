# 🐳 บทที่ 3: Pods - หน่วยพื้นฐานของ Kubernetes

## 📖 Pod คืออะไร

**Pod** คือหน่วยเล็กที่สุดใน Kubernetes ที่ใช้รัน Container

### ความสำคัญของ Pod

- 🎯 **Atomic Unit**: Pod คือหน่วยที่เล็กที่สุดที่ Kubernetes สร้าง/จัดการได้
- 📦 **Container Wrapper**: Pod ห่อหุ้ม 1 หรือหลาย Container
- 🌐 **Shared Network**: Containers ใน Pod เดียวกันใช้ IP address เดียวกัน
- 💾 **Shared Storage**: Containers ใน Pod เดียวกันแชร์ Volume ได้
- 🔄 **Lifecycle**: Containers ใน Pod มี lifecycle เดียวกัน (start/stop พร้อมกัน)

### Single-container Pod vs Multi-container Pod

```
┌─────────────────────────┐     ┌──────────────────────────────┐
│  Single-container Pod   │     │   Multi-container Pod        │
│                         │     │                              │
│  ┌──────────────────┐   │     │  ┌──────────┐  ┌──────────┐ │
│  │  Main Container  │   │     │  │   Main   │  │ Sidecar  │ │
│  │     (nginx)      │   │     │  │Container │  │Container │ │
│  └──────────────────┘   │     │  │  (app)   │  │  (log)   │ │
│                         │     │  └──────────┘  └──────────┘ │
│  IP: 10.1.0.5           │     │  IP: 10.1.0.6                │
└─────────────────────────┘     └──────────────────────────────┘
```

**Use Cases:**

- **Single-container**: ส่วนใหญ่ใช้แบบนี้ (1 Pod = 1 Container)
- **Multi-container**: Sidecar pattern (เช่น logging, monitoring, proxy)

## 🚀 สร้าง Pod ด้วยคำสั่ง

### วิธีที่ 1: Imperative (สั่งตรงๆ)

```bash
kubectl run nginx-pod --image=nginx --port=80
```

**ผลลัพธ์:**

```
pod/nginx-pod created
```

**คำอธิบาย:**

- `kubectl run`: คำสั่งสร้าง Pod
- `nginx-pod`: ชื่อ Pod
- `--image=nginx`: Docker image ที่จะใช้
- `--port=80`: Container port

### วิธีที่ 2: ใช้ Dry-run เพื่อสร้าง YAML

```bash
kubectl run nginx-pod --image=nginx --port=80 --dry-run=client -o yaml > pod.yaml
```

คำสั่งนี้จะไม่สร้าง Pod จริงๆ แต่จะแสดง YAML manifest ออกมา

## 📝 สร้าง Pod ด้วย YAML Manifest

### ตัวอย่างที่ 1: Pod พื้นฐาน

สร้างไฟล์ `nginx-pod.yaml`:

```yaml
apiVersion: v1 # API version ของ Pod
kind: Pod # ชนิดของ resource
metadata:
  name: nginx-pod # ชื่อ Pod (ต้องไม่ซ้ำใน namespace เดียวกัน)
  labels: # Labels สำหรับจัดกลุ่ม
    app: nginx
    environment: dev
spec: # คุณสมบัติของ Pod
  containers: # รายการ containers
    - name: nginx # ชื่อ container
      image: nginx:1.27 # Docker image และ tag
      ports:
        - containerPort: 80 # Port ที่ container เปิดให้บริการ
          protocol: TCP
```

**Apply manifest:**

```bash
kubectl apply -f nginx-pod.yaml
```

**ผลลัพธ์:**

```
pod/nginx-pod created
```

### ตัวอย่างที่ 2: Pod พร้อม Resource Limits

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-with-limits
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
      resources: # จำกัด resource
        requests: # ต้องการขั้นต่ำ
          memory: "64Mi" # RAM 64 MB
          cpu: "250m" # 0.25 CPU core
        limits: # ใช้ได้สูงสุด
          memory: "128Mi" # RAM 128 MB
          cpu: "500m" # 0.5 CPU core
```

**Apply:**

```bash
kubectl apply -f nginx-with-limits.yaml
```

**คำอธิบาย Resource:**

- **requests**: resource ขั้นต่ำที่ Pod ต้องการ (Scheduler จะหา Node ที่มีพอ)
- **limits**: resource สูงสุดที่ Pod สามารถใช้ได้ (เกินจะโดน kill)
- **CPU**: `1` = 1 core, `500m` = 0.5 core, `1000m` = 1 core
- **Memory**: `Mi` = Mebibyte, `Gi` = Gibibyte

### ตัวอย่างที่ 3: Pod พร้อม Environment Variables

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-with-env
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
      env: # Environment variables
        - name: APP_NAME # ชื่อตัวแปร
          value: "My Web App" # ค่าคงที่
        - name: ENVIRONMENT
          value: "development"
        - name: LOG_LEVEL
          value: "debug"
```

**Apply:**

```bash
kubectl apply -f nginx-with-env.yaml
```

## 🔍 ตรวจสอบ Pods

### ดูรายการ Pods

```bash
kubectl get pods
```

**ผลลัพธ์:**

```
NAME                READY   STATUS    RESTARTS   AGE
nginx-pod           1/1     Running   0          2m
nginx-with-limits   1/1     Running   0          1m
```

**คำอธิบาย:**

- **READY**: `1/1` = containers พร้อมใช้งาน/จำนวนทั้งหมด
- **STATUS**: สถานะของ Pod
- **RESTARTS**: จำนวนครั้งที่ restart
- **AGE**: อายุของ Pod

### Pod Status ที่พบบ่อย

| Status                | ความหมาย                          |
| --------------------- | --------------------------------- |
| **Pending**           | กำลังรอ Schedule ไปยัง Node       |
| **ContainerCreating** | กำลังสร้าง Container              |
| **Running**           | Pod ทำงานปกติ                     |
| **Succeeded**         | Container ทำงานเสร็จและหยุดแล้ว   |
| **Failed**            | Container ทำงานผิดพลาดและหยุด     |
| **CrashLoopBackOff**  | Container crash แล้ว restart ซ้ำๆ |
| **ImagePullBackOff**  | ดึง image ไม่สำเร็จ               |
| **Unknown**           | ไม่สามารถติดต่อ Pod ได้           |

### ดูรายละเอียดเพิ่มเติม (Wide output)

```bash
kubectl get pods -o wide
```

**ผลลัพธ์:**

```
NAME        READY   STATUS    RESTARTS   AGE   IP           NODE             NOMINATED NODE   READINESS GATES
nginx-pod   1/1     Running   0          5m    10.1.0.10    docker-desktop   <none>           <none>
```

จะเห็น:

- **IP**: IP address ของ Pod
- **NODE**: Node ที่ Pod รันอยู่

### ดูรายละเอียดแบบ YAML

```bash
kubectl get pod nginx-pod -o yaml
```

จะแสดง manifest แบบเต็ม พร้อม status ที่ Kubernetes เพิ่มเข้ามา

### ดูรายละเอียดแบบ JSON

```bash
kubectl get pod nginx-pod -o json
```

## 🔬 ตรวจสอบรายละเอียด Pod (Describe)

```bash
kubectl describe pod nginx-pod
```

**ผลลัพธ์:** (ย่อ)

```
Name:             nginx-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             docker-desktop/192.168.65.3
Start Time:       Thu, 31 Oct 2024 10:00:00 +0700
Labels:           app=nginx
                  environment=dev
Status:           Running
IP:               10.1.0.10
Containers:
  nginx:
    Container ID:   docker://abc123...
    Image:          nginx:1.27
    Port:           80/TCP
    State:          Running
      Started:      Thu, 31 Oct 2024 10:00:05 +0700
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-xxxxx (ro)
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  2m    default-scheduler  Successfully assigned default/nginx-pod to docker-desktop
  Normal  Pulling    2m    kubelet            Pulling image "nginx:1.27"
  Normal  Pulled     2m    kubelet            Successfully pulled image "nginx:1.27"
  Normal  Created    2m    kubelet            Created container nginx
  Normal  Started    2m    kubelet            Started container nginx
```

**ส่วนสำคัญ:**

- **Labels**: ป้ายกำกับของ Pod
- **IP**: IP address ของ Pod
- **Containers**: รายละเอียด containers
- **Events**: เหตุการณ์ที่เกิดขึ้น (มีประโยชน์มากในการ debug)

## 📊 ดู Logs ของ Pod

### ดู logs

```bash
kubectl logs nginx-pod
```

**ตัวอย่างผลลัพธ์:**

```
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
...
2024/10/31 03:00:00 [notice] 1#1: start worker processes
```

### ดู logs แบบ real-time (Follow)

```bash
kubectl logs -f nginx-pod
```

กด `Ctrl+C` เพื่อหยุด

### ดู logs ของ Pod ที่มีหลาย Containers

```bash
kubectl logs nginx-pod -c nginx
```

- `-c nginx`: ระบุชื่อ container (ถ้ามีหลาย containers)

### ดู logs ย้อนหลัง

```bash
# 100 บรรทัดล่าสุด
kubectl logs nginx-pod --tail=100

# logs ใน 1 ชั่วโมงที่ผ่านมา
kubectl logs nginx-pod --since=1h

# logs ใน 30 นาทีที่ผ่านมา
kubectl logs nginx-pod --since=30m
```

## 🔧 เข้าถึง Pod (Exec)

### เข้า Shell ของ Pod

```bash
kubectl exec -it nginx-pod -- /bin/bash
```

**คำอธิบาย:**

- `-it`: Interactive terminal
- `--`: แยกคำสั่ง kubectl กับคำสั่งที่จะรันใน Pod
- `/bin/bash`: Shell ที่จะใช้

**ตัวอย่างภายใน Pod:**

```bash
root@nginx-pod:/# ls
bin  boot  dev  docker-entrypoint.d  docker-entrypoint.sh  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

root@nginx-pod:/# cat /etc/nginx/nginx.conf
...

root@nginx-pod:/# exit
```

### รันคำสั่งเดียวใน Pod

```bash
# ดู environment variables
kubectl exec nginx-pod -- env

# ดูไฟล์
kubectl exec nginx-pod -- ls /usr/share/nginx/html

# ดูเนื้อหาไฟล์
kubectl exec nginx-pod -- cat /usr/share/nginx/html/index.html
```

### ถ้า Pod มีหลาย Containers

```bash
kubectl exec -it nginx-pod -c nginx -- /bin/bash
```

## 🌐 Port Forwarding

ทดลองเข้าถึง Pod จากเครื่องเรา

```bash
kubectl port-forward nginx-pod 8080:80
```

**คำอธิบาย:**

- `8080`: Port บนเครื่องเรา
- `80`: Port ของ Pod

**ผลลัพธ์:**

```
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

เปิด Browser ไปที่ `http://localhost:8080` จะเห็นหน้า Nginx

กด `Ctrl+C` เพื่อหยุด port forwarding

## 🔄 แก้ไข Pod

### วิธีที่ 1: Edit แบบ Interactive

```bash
kubectl edit pod nginx-pod
```

จะเปิด text editor (vi/nano) ให้แก้ไข manifest

⚠️ **ข้อจำกัด**: แก้ไขได้เฉพาะบาง field เท่านั้น (เช่น image, resources)

### วิธีที่ 2: Apply YAML ใหม่

แก้ไขไฟล์ `nginx-pod.yaml` แล้ว apply อีกครั้ง:

```bash
kubectl apply -f nginx-pod.yaml
```

⚠️ **ข้อจำกัด**: บาง field แก้ไม่ได้ (ต้องลบแล้วสร้างใหม่)

### วิธีที่ 3: Delete แล้วสร้างใหม่

```bash
kubectl delete -f nginx-pod.yaml
kubectl apply -f nginx-pod.yaml
```

หรือ

```bash
kubectl replace --force -f nginx-pod.yaml
```

## 🗑️ ลบ Pod

### ลบด้วยชื่อ

```bash
kubectl delete pod nginx-pod
```

**ผลลัพธ์:**

```
pod "nginx-pod" deleted
```

### ลบด้วย YAML

```bash
kubectl delete -f nginx-pod.yaml
```

### ลบหลาย Pods

```bash
kubectl delete pod nginx-pod nginx-with-limits nginx-with-env
```

### ลบด้วย Label Selector

```bash
kubectl delete pods -l app=nginx
```

จะลบ Pods ทั้งหมดที่มี label `app=nginx`

### ลบทั้งหมดใน Namespace

```bash
kubectl delete pods --all
```

⚠️ **ระวัง**: จะลบ Pods ทั้งหมดใน namespace ปัจจุบัน

## 🏷️ Labels และ Selectors

### ดู Labels

```bash
kubectl get pods --show-labels
```

**ผลลัพธ์:**

```
NAME        READY   STATUS    RESTARTS   AGE   LABELS
nginx-pod   1/1     Running   0          5m    app=nginx,environment=dev
```

### Filter ด้วย Label Selector

```bash
# เท่ากับ
kubectl get pods -l app=nginx

# ไม่เท่ากับ
kubectl get pods -l app!=nginx

# มี label นี้
kubectl get pods -l environment

# ไม่มี label นี้
kubectl get pods -l '!environment'

# OR condition
kubectl get pods -l 'app in (nginx,apache)'

# AND condition
kubectl get pods -l app=nginx,environment=dev
```

### เพิ่ม Label

```bash
kubectl label pod nginx-pod version=1.0
```

### แก้ไข Label (ต้องใช้ --overwrite)

```bash
kubectl label pod nginx-pod version=2.0 --overwrite
```

### ลบ Label

```bash
kubectl label pod nginx-pod version-
```

## 🐛 Debug Pods

### ปัญหา: Pod ไม่ขึ้น (ImagePullBackOff)

```bash
kubectl describe pod nginx-pod
```

**ตัวอย่าง Events:**

```
Events:
  Type     Reason     Age   From     Message
  ----     ------     ----  ----     -------
  Warning  Failed     1m    kubelet  Failed to pull image "nginx:wrong-tag": rpc error: code = Unknown desc = Error response from daemon: manifest for nginx:wrong-tag not found
  Warning  Failed     1m    kubelet  Error: ImagePullBackOff
```

**วิธีแก้:**

- ตรวจสอบ image name และ tag
- ตรวจสอบ Docker registry credentials (ถ้าใช้ private registry)

### ปัญหา: Pod ขึ้นแล้วแต่ Crash (CrashLoopBackOff)

```bash
# ดู logs
kubectl logs nginx-pod

# ดู logs ของ Pod ที่ crash ไปแล้ว
kubectl logs nginx-pod --previous
```

**สาเหตุที่พบบ่อย:**

- Application error
- Missing environment variables
- Port ถูกใช้งานอยู่แล้ว
- Resource ไม่พอ

### ปัญหา: Pod Pending

```bash
kubectl describe pod nginx-pod
```

**สาเหตุที่พบบ่อย:**

- ไม่มี Node ที่มี resource เพียงพอ
- PersistentVolume ไม่พร้อม
- Node affinity/anti-affinity ไม่ตรงเงื่อนไข

## 📚 สรุปคำสั่งสำคัญ

| คำสั่ง                                 | คำอธิบาย              |
| -------------------------------------- | --------------------- |
| `kubectl run <name> --image=<image>`   | สร้าง Pod แบบเร็ว     |
| `kubectl apply -f <file>`              | สร้าง Pod จาก YAML    |
| `kubectl get pods`                     | ดูรายการ Pods         |
| `kubectl get pod <name> -o yaml`       | ดู manifest แบบ YAML  |
| `kubectl describe pod <name>`          | ดูรายละเอียด Pod      |
| `kubectl logs <name>`                  | ดู logs               |
| `kubectl logs -f <name>`               | ดู logs แบบ real-time |
| `kubectl exec -it <name> -- /bin/bash` | เข้า shell ของ Pod    |
| `kubectl port-forward <name> 8080:80`  | Port forwarding       |
| `kubectl delete pod <name>`            | ลบ Pod                |
| `kubectl label pod <name> key=value`   | เพิ่ม label           |
| `kubectl get pods -l key=value`        | Filter ด้วย label     |

## 📝 แบบฝึกหัด

ลองสร้าง Pod เองดูนะ! 💪

### 1. สร้าง Pod ชื่อ `apache-pod` ใช้ image `httpd:2.4`

<details>
<summary>คำตอบ</summary>

```bash
kubectl run apache-pod --image=httpd:2.4 --port=80
```

หรือ

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: apache-pod
spec:
  containers:
    - name: apache
      image: httpd:2.4
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f apache-pod.yaml
```

</details>

### 2. ตรวจสอบว่า Pod ทำงานหรือไม่

<details>
<summary>คำตอบ</summary>

```bash
kubectl get pod apache-pod
kubectl describe pod apache-pod
```

</details>

### 3. เข้า Shell ของ Pod และดูไฟล์ index.html

<details>
<summary>คำตอบ</summary>

```bash
kubectl exec -it apache-pod -- /bin/bash
cat /usr/local/apache2/htdocs/index.html
exit
```

</details>

### 4. ทำ Port forwarding และเปิด Browser ดู

<details>
<summary>คำตอบ</summary>

```bash
kubectl port-forward apache-pod 8080:80
```

เปิด Browser: `http://localhost:8080`

</details>

### 5. ลบ Pod

<details>
<summary>คำตอบ</summary>

```bash
kubectl delete pod apache-pod
```

</details>

## 🎯 สรุปบทที่ 3

✅ Pod คือหน่วยเล็กที่สุดใน Kubernetes สำหรับรัน Container  
✅ สร้าง Pod ได้ทั้งแบบ imperative (`kubectl run`) และ declarative (YAML)  
✅ ใช้ `kubectl get`, `describe`, `logs`, `exec` เพื่อตรวจสอบและ debug  
✅ Labels ใช้สำหรับจัดกลุ่มและ filter Pods  
✅ Port forwarding ใช้ทดสอบเข้าถึง Pod จากเครื่องเรา

📝 **Note:**

- ส่วนใหญ่เราจะไม่สร้าง Pod โดยตรง แต่ใช้ **Deployment** แทน (จะเรียนในบทถัดไป)
- Deployment จะสร้างและจัดการ Pods ให้เราอัตโนมัติ

---

**ถัดไป:** [บทที่ 4: Deployments - การจัดการแอปพลิเคชัน](./04-deployments.md) 🚀
