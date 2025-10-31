# 🚀 Kubernetes Workshop สำหรับผู้เริ่มต้น

ยินดีต้อนรับสู่ Workshop Kubernetes สำหรับผู้เริ่มต้น! 🎉

## 🎯 วัตถุประสงค์

หลังจากเรียนจบ Workshop นี้ คุณจะสามารถ:

- ✅ ใช้ `kubectl` สร้างและจัดการ Pod, Deployment, Service, ConfigMap, Secret ได้
- ✅ เข้าใจโครงสร้างการทำงานของ Kubernetes
- ✅ อ่านและเขียน manifest YAML ได้
- ✅ Deploy แอปพลิเคชัน web ผ่าน Kubernetes ได้ครบวงจร

## 📚 เนื้อหาของ Workshop

### [บทที่ 1: บทนำเกี่ยวกับ Kubernetes](./01-introduction.md)

- Kubernetes คืออะไร
- เหตุผลที่ควรใช้ Kubernetes
- สถาปัตยกรรมของ Kubernetes

### [บทที่ 2: การเตรียมเครื่อง (Setup)](./02-setup.md)

- เปิด Kubernetes ใน Docker Desktop
- ตรวจสอบ Cluster
- ตั้งค่า Context

### [บทที่ 3: Pods - หน่วยพื้นฐานของ Kubernetes](./03-pods.md)

- Pod คืออะไร
- การสร้างและจัดการ Pod
- การตรวจสอบสถานะและ Debug

### [บทที่ 4: Deployments - การจัดการแอปพลิเคชัน](./04-deployments.md)

- Deployment คืออะไร
- การ Scale, Update และ Rollback
- Rolling Update Strategy

### [บทที่ 5: ReplicaSet, StatefulSet และ DaemonSet](./05-controllers.md)

- ReplicaSet vs StatefulSet
- StatefulSet และ Headless Service
- DaemonSet และการใช้งาน

### [บทที่ 6: Networking และ Services](./06-networking.md)

- Service Types: ClusterIP, NodePort, LoadBalancer
- DNS ใน Kubernetes
- Headless Service

### [บทที่ 7: Storage ใน Kubernetes](./07-storage.md)

- Volume Types: emptyDir, hostPath
- PersistentVolume และ PersistentVolumeClaim
- การ Mount Volume

### [บทที่ 8: Configuration Management](./08-configuration.md)

- ConfigMap
- Secret
- การใช้งานใน Pod

### [บทที่ 9: Hands-on Workshop - สร้าง Web Application](./09-hands-on.md)

- สร้าง Web App แบบครบวงจร
- ใช้ Deployment + Service + ConfigMap + Secret + PVC
- Scale, Update และ Rollback
- เข้าถึงจาก Browser

### [บทที่ 10: Clean-up](./10-cleanup.md)

- การลบ Resources
- ตรวจสอบ Cluster

## 💻 ความต้องการของระบบ

- **Docker Desktop** พร้อม Kubernetes เปิดใช้งานแล้ว
- **kubectl** CLI (มาพร้อม Docker Desktop)
- RAM อย่างน้อย 4 GB สำหรับ Kubernetes
- เนื้อที่ว่างในดิสก์อย่างน้อย 10 GB

## 🏃 เริ่มต้นอย่างไร

1. ตรวจสอบว่า Docker Desktop ติดตั้งและเปิด Kubernetes แล้ว
2. เปิด Terminal/PowerShell
3. ทดสอบว่า kubectl ใช้งานได้: `kubectl version --client`
4. เริ่มจาก [บทที่ 1](./01-introduction.md)

## 📖 วิธีใช้เอกสารนี้

- อ่านเอกสารตามลำดับบทเรียน
- ทำตามตัวอย่างคำสั่งและ manifest ที่แสดง
- ทดลองเปลี่ยนแปลงค่าต่างๆ เพื่อเรียนรู้
- อย่าลืม Clean-up หลังจากแต่ละบทเพื่อไม่ให้ Resources ซ้ำกัน

## 🆘 ช่วยเหลือและแหล่งข้อมูลเพิ่มเติม

- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/)

---

**สนุกกับการเรียนรู้ Kubernetes! 🎓**
