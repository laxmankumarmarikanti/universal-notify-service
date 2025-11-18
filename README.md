# universal-notify-service
Push notification Application

# Push Notification Platform (Open Source)

A fully modular, scalable, open-source push notification system built with Node.js.  
Supports multiple protocols including **FCM, APNs, WebPush**, and easily extensible for **Email/SMS/WhatsApp**.

## 🚀 Goals
- Understand end-to-end system design
- Build modular protocol drivers
- Implement queues, retry logic, scheduling, and delivery workers
- Learn production-grade architecture

## 🏗 Architecture (High Level)
- **API Service** → Device registration + create messages  
- **Message Scheduler** → Scheduled & delayed sends  
- **Queue System** → Redis/BullMQ  
- **Delivery Workers** → Send to FCM/APNs/WebPush  
- **Retry Engine** → Exponential backoff  
- **Monitoring** → Prometheus + Grafana  
- **Docs** → Complete system design inside `/docs`

## 📂 Project Structure
See `/docs` for detailed design and `/src` for implementation.

## 📜 Tech Stack
- Node.js (TypeScript optional → can be added later)
- Redis + BullMQ (queue)
- PostgreSQL (device + message metadata)
- Prometheus & Grafana
- Docker (local development)

## 📌 Status
✔ Repository initialized  
✔ Design phase started  
⬜ Implement API  
⬜ Implement FCM Driver  
⬜ Implement Queue Worker  
⬜ Deployment  
⬜ Monitoring

## 🤝 Contributing
This project is structured to help you learn. Feel free to add design notes or questions as issues.

## 📄 License
MIT License
