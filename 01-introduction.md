# 🧠 บทที่ 1: บทนำเกี่ยวกับ Kubernetes

## 📖 Kubernetes คืออะไร

**Kubernetes** (มักเรียกสั้นๆ ว่า **K8s**) คือระบบ Open-source สำหรับการจัดการ (orchestrate) container applications โดยอัตโนมัติ

- **K8s** มาจาก K + ubernete (8 ตัวอักษร) + s
- พัฒนาโดย Google และปัจจุบันดูแลโดย Cloud Native Computing Foundation (CNCF)
- ใช้ในองค์กรชั้นนำทั่วโลก เช่น Google, Microsoft, Netflix, Spotify

## 🤔 ทำไมต้องใช้ Kubernetes?

### ปัญหาของการ Deploy แบบเดิม

```
❌ Deploy บน Server แบบดั้งเดิม
   - ติดตั้งยาก จัดการยาก
   - Resource ไม่ได้ใช้อย่างมีประสิทธิภาพ
   - Scale ไม่ได้หรือทำยาก

❌ ใช้ Container แต่ไม่มี Orchestration
   - ต้อง SSH เข้าไป start/stop container เอง
   - ถ้า container ตาย ต้อง restart เอง
   - Load Balancing ทำยาก
   - Update application ต้อง downtime
```

### ✅ Kubernetes ช่วยแก้ปัญหาอะไรบ้าง

| ปัญหา                   | วิธีแก้ของ Kubernetes                                          |
| ----------------------- | -------------------------------------------------------------- |
| Container ตายบ่อย       | **Self-healing** - restart container อัตโนมัติ                 |
| Traffic เยอะ ต้อง Scale | **Auto-scaling** - เพิ่ม/ลด Pods อัตโนมัติ                     |
| Update แล้ว Error       | **Rollback** - ย้อนกลับ version เดิมได้ทันที                   |
| จัดการหลาย Server       | **Declarative Configuration** - ใช้ไฟล์ YAML บอกสิ่งที่ต้องการ |
| Resource ไม่พอ          | **Resource Management** - จัดสรร CPU/Memory อัตโนมัติ          |
| Load Balancing          | **Service Discovery** - กระจาย traffic อัตโนมัติ               |

## 🏗️ สถาปัตยกรรมของ Kubernetes

Kubernetes Cluster ประกอบด้วย 2 ส่วนหลัก:

```
┌────────────────────────────────────────────────────────────┐
│                   Kubernetes Cluster                        │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Control Plane (Master Node)                  │  │
│  │                                                       │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │ API Server  │  │  Scheduler   │  │ Controller │  │  │
│  │  │             │  │              │  │  Manager   │  │  │
│  │  └─────────────┘  └──────────────┘  └────────────┘  │  │
│  │                                                       │  │
│  │  ┌─────────────────────────────────────────────┐    │  │
│  │  │           etcd (Database)                   │    │  │
│  │  └─────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Worker     │  │   Worker     │  │   Worker     │     │
│  │   Node 1     │  │   Node 2     │  │   Node 3     │     │
│  │              │  │              │  │              │     │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │     │
│  │ │ Kubelet  │ │  │ │ Kubelet  │ │  │ │ Kubelet  │ │     │
│  │ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │     │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │     │
│  │ │ Kube-    │ │  │ │ Kube-    │ │  │ │ Kube-    │ │     │
│  │ │ Proxy    │ │  │ │ Proxy    │ │  │ │ Proxy    │ │     │
│  │ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │     │
│  │              │  │              │  │              │     │
│  │  🐋 Pods      │  │  🐋 Pods      │  │  🐋 Pods      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└────────────────────────────────────────────────────────────┘
```

### 1️⃣ Control Plane (Master Node)

ทำหน้าที่เป็นสมองของ Cluster

| Component              | หน้าที่                                           |
| ---------------------- | ------------------------------------------------- |
| **API Server**         | จุดกลางในการสื่อสารทั้งหมด รับคำสั่งจาก `kubectl` |
| **Scheduler**          | เลือก Node ที่เหมาะสมในการรัน Pod ใหม่            |
| **Controller Manager** | ดูแลให้ระบบอยู่ในสถานะที่ต้องการ (desired state)  |
| **etcd**               | Database สำหรับเก็บข้อมูลทั้งหมดของ Cluster       |

### 2️⃣ Worker Node

ทำหน้าที่รัน Applications จริงๆ

| Component             | หน้าที่                                             |
| --------------------- | --------------------------------------------------- |
| **Kubelet**           | Agent ที่รันบน Node แต่ละตัว ดูแล Pods ใน Node นั้น |
| **Kube-proxy**        | จัดการ Network routing และ Load Balancing           |
| **Container Runtime** | ตัวรัน Container เช่น Docker, containerd            |

### 3️⃣ Pod

- **Pod** คือหน่วยเล็กที่สุดใน Kubernetes
- Pod = 1 หรือหลาย Container ที่รันร่วมกัน
- Containers ใน Pod เดียวกันแชร์:
  - Network (IP address เดียวกัน)
  - Storage (Volume เดียวกัน)
  - Lifecycle (start/stop พร้อมกัน)

```
┌─────────────────────────────┐
│         Pod                  │
│                              │
│  ┌──────────┐  ┌──────────┐ │
│  │Container │  │Container │ │
│  │   #1     │  │   #2     │ │
│  │          │  │          │ │
│  │  nginx   │  │ sidecar  │ │
│  └──────────┘  └──────────┘ │
│                              │
│  Shared: Network & Storage   │
└─────────────────────────────┘
```

## 🔑 แนวคิดสำคัญของ Kubernetes

### 1. Declarative Configuration (บอกสิ่งที่ต้องการ)

```yaml
# ไม่ต้องบอกขั้นตอน แค่บอกว่าต้องการอะไร
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3 # ฉันต้องการ nginx 3 ตัว
  template:
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

Kubernetes จะจัดการให้เองว่าจะสร้าง/ลบ Pod ยังไงให้ได้ตามที่ต้องการ

### 2. Desired State vs Current State

```
Desired State (สิ่งที่เราต้องการ)
├─ กำหนดใน YAML manifest
└─ "ฉันต้องการ nginx 3 Pods"

Current State (สถานะปัจจุบัน)
├─ สิ่งที่เกิดขึ้นจริงใน Cluster
└─ "ตอนนี้มี nginx 2 Pods"

→ Controller จะทำงานเพื่อให้ Current State = Desired State
→ Controller จะสร้าง Pod เพิ่ม 1 ตัว
```

### 3. Labels และ Selectors

**Labels** = ป้ายกำกับสำหรับ Resource

```yaml
metadata:
  labels:
    app: nginx
    environment: production
    tier: frontend
```

**Selectors** = เลือก Resource ตาม Labels

```yaml
selector:
  matchLabels:
    app: nginx
```

## 📦 Kubernetes Objects ที่สำคัญ

| Object         | คำอธิบาย                                           |
| -------------- | -------------------------------------------------- |
| **Pod**        | หน่วยเล็กที่สุด รัน container                      |
| **Deployment** | จัดการ Pods ให้มีจำนวนตามต้องการ, Update, Rollback |
| **Service**    | เปิด endpoint ให้เข้าถึง Pods, Load Balancing      |
| **ConfigMap**  | เก็บ configuration แบบ key-value                   |
| **Secret**     | เก็บข้อมูลลับ เช่น password, token                 |
| **Volume**     | พื้นที่เก็บข้อมูล (storage)                        |
| **Namespace**  | แบ่งกลุ่ม resources ใน cluster                     |

## 🎯 Workflow การทำงานของ Kubernetes

```
1. เขียน YAML Manifest
   ├─ กำหนดสิ่งที่ต้องการ (Desired State)
   └─ เช่น "ต้องการ nginx 3 Pods"

2. Apply ด้วย kubectl
   └─ kubectl apply -f deployment.yaml

3. API Server รับคำสั่ง
   ├─ ตรวจสอบและเก็บลง etcd
   └─ แจ้ง Controller Manager

4. Controller Manager ตรวจสอบ
   ├─ เทียบ Desired State กับ Current State
   └─ ถ้าไม่ตรงกัน → สั่งให้ Scheduler สร้าง Pod

5. Scheduler เลือก Node
   ├─ หา Node ที่มี resource เพียงพอ
   └─ สั่งให้ Kubelet สร้าง Pod

6. Kubelet สร้าง Pod
   ├─ Pull Docker Image
   ├─ สร้าง Container
   └─ รายงานสถานะกลับไปยัง API Server

7. Kube-proxy ตั้งค่า Network
   └─ ให้ Pod สามารถติดต่อกันได้
```

## 🌟 ข้อดีของ Kubernetes

✅ **High Availability** - มี self-healing, ถ้า Pod ตายจะสร้างใหม่อัตโนมัติ  
✅ **Scalability** - Scale up/down ได้ง่าย  
✅ **Portability** - รันได้ทุกที่ (On-premise, Cloud, Hybrid)  
✅ **Rollback** - ย้อนกลับ version ได้ทันที  
✅ **Resource Optimization** - ใช้ resource อย่างมีประสิทธิภาพ  
✅ **Declarative** - ใช้ไฟล์ YAML จัดการทุกอย่าง (Infrastructure as Code)

## 🚨 ข้อควรระวัง

❌ **Learning Curve สูง** - แนวคิดเยอะ ต้องใช้เวลาเรียนรู้  
❌ **Overhead** - ใช้ resource มาก (RAM, CPU) สำหรับ Cluster  
❌ **Complexity** - สำหรับโปรเจคเล็กๆ อาจจะ overkill

## 📚 สรุปบทที่ 1

✅ Kubernetes คือระบบจัดการ Container แบบอัตโนมัติ  
✅ ช่วยแก้ปัญหา Scaling, High Availability, Deployment  
✅ ประกอบด้วย Control Plane (สมอง) และ Worker Nodes (ทำงานจริง)  
✅ ใช้ Declarative Configuration - บอกสิ่งที่ต้องการใน YAML  
✅ Objects สำคัญ: Pod, Deployment, Service, ConfigMap, Secret

---

**ถัดไป:** [บทที่ 2: การเตรียมเครื่อง (Setup)](./02-setup.md) 🚀
