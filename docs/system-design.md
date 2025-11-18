# System Design — Push Notification Platform

## 1. Objectives
- Support multiple push protocols (FCM, APNs, WebPush)
- Modular provider architecture
- High throughput message delivery
- Reliable retries and backoff
- Horizontal scaling using workers
- Monitoring + logs + queue metrics
- Simple to extend (add Email, SMS, WhatsApp)

## 2. High Level Components
1. **API Service**
   - Register device tokens
   - Create message
   - Store metadata in PostgreSQL

2. **Scheduler**
   - Handles scheduled/delayed messages
   - Push jobs into queue

3. **Queue System (Redis + BullMQ)**
   - Worker pulls jobs
   - Tracks attempts, failures, backoff

4. **Delivery Workers**
   - Use protocol drivers
   - Each provider has its own module

5. **Protocol Drivers**
   - `drivers/fcm/`
   - `drivers/apns/`
   - `drivers/webpush/`

6. **Retry & Error Engine**
   - Handles retriable vs non-retriable errors
   - Push to DLQ if permanent failure

7. **Monitoring**
   - Prometheus metrics for queue depth, worker status
   - Grafana dashboards

## 3. Data Flow
Client → API → DB → Queue → Worker → Provider (FCM/APNs/WebPush) → Response → Logs/Analytics

## 4. Sequence Diagram (text)
User → API: POST /message  
API → DB: save  
API → Queue: enqueue delivery  
Worker → Queue: get job  
Worker → Provider: send  
Provider → Worker: success/failure  
Worker → DB: update status  
