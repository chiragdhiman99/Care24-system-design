# Care24 — System Design 🏥

> Production-level system design for an elderly 
> care platform connecting families with caregivers.

## 🚀 Tech Stack
| Layer | Technology |
|-------|-----------|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| AI/ML | LangChain, Gemini, Groq |
| Real-time | Socket.io |
| Payment | Razorpay |
| Hosting | Vercel + Render |
| Cache | Redis |
| Queue | RabbitMQ |

## 📐 System Design Diagrams
1. High Level Architecture
2. Tech Stack Diagram
3. Database Design (11 Models)
4. API Design
5. RAG Pipeline Flow
6. User Flow Diagrams
7. Security Design — Defense in Depth
8. Scaling Design
9. Scale Estimation
10. Caching Strategy
11. WebSocket Design
12. Message Queue
13. Trade-offs

## 👥 Roles
- Family/User — Book caregivers for elderly parents
- Caregiver — Accept bookings, chat with families
- Admin — Verify caregivers, manage platform

## 🤖 AI Chatbot
- RAG 1 — Medical queries
- RAG 2 — Website queries  
- RAG 3 — General conversation
