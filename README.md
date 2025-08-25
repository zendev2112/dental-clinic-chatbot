# 🦷 Dental Clinic WhatsApp Chatbot

A comprehensive WhatsApp chatbot for dental clinics that handles appointment booking, patient management, and automated reminders using a functional programming approach with ES6 modules.

## 🏗️ System Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   WhatsApp      │    │   Node.js        │    │   External      │
│   Users         │◄──►│   Chatbot        │◄──►│   Services      │
│                 │    │   Server         │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │                         │
                              ▼                         │
                       ┌─────────────────┐             │
                       │  Session Store  │             │
                       │  (In-Memory)    │             │
                       └─────────────────┘             │
                                                       │
                    ┌──────────────────────────────────┤
                    │                                  │
                    ▼                                  ▼
            ┌──────────────┐                 ┌─────────────────┐
            │   Airtable   │                 │ Google Calendar │
            │   Database   │                 │      API        │
            │              │                 │                 │
            │ • Patients   │                 │ • Availability  │
            │ • Appts      │                 │ • Bookings      │
            │ • History    │                 │ • Events        │
            └──────────────┘                 └─────────────────┘
```

## ✨ Features

### 🤖 Conversational AI

- **Natural Language Processing** in Spanish
- **Intent Classification** for booking, info, and support requests
- **Context-Aware Responses** maintaining conversation flow
- **Multi-Step Booking Process** with validation

### 📅 Appointment Management

- **Real-time Availability** checking via Google Calendar
- **Automatic Booking** with conflict prevention
- **Service Types** (General, Cleaning, Orthodontics, Endodontics, etc.)
- **Flexible Date Selection** (today, tomorrow, this week, specific dates)

### 📊 Data Management

- **Airtable Integration** for patient and appointment storage
- **Message Logging** for audit trails and analytics
- **Session Management** with automatic timeout
- **Patient Records** with contact history

### 🔔 Automated Reminders

- **24-hour Advance Notifications** via WhatsApp
- **Cron-based Scheduler** for reliable delivery
- **Reminder Tracking** to prevent duplicates

### 👨‍💼 Admin Features

- **Daily Reports** (`/today` command)
- **Weekly Overview** (`/week` command)
- **Real-time Statistics** (confirmed, pending, cancelled)

### 🛡️ Security & Reliability

- **Environment Variables** for secure configuration
- **Error Handling** with user-friendly messages
- **Rate Limiting** protection
- **Graceful Degradation** and fallback options

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Airtable account and API key
- Google Calendar API credentials
- WhatsApp account for bot connection

### Installation

1. **Clone and Setup**

```bash
git clone <repository>
cd chatbot-2
npm install
```

2. **Environment Configuration**

```bash
cp .env.example .env
# Edit .env with your credentials
```

3. **Start the Bot**

```bash
npm run dev
```

4. **Scan QR Code**

- QR code will appear in terminal
- Scan with WhatsApp to connect bot

## ⚙️ Configuration

### Environment Variables

```env
# WhatsApp Configuration
WHATSAPP_SESSION_NAME=dental-clinic-bot

# Airtable Configuration
AIRTABLE_API_KEY=your_airtable_api_key
AIRTABLE_BASE_ID=your_airtable_base_id

# Google Calendar API
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REFRESH_TOKEN=your_google_refresh_token
GOOGLE_CALENDAR_ID=your_calendar_id

# Clinic Settings
CLINIC_NAME=Clínica Dental
CLINIC_ADDRESS=Av. Corrientes 1234, CABA
CLINIC_PHONE=+54911234567
CLINIC_OPEN_HOUR=9
CLINIC_CLOSE_HOUR=18
CLINIC_WORKING_DAYS=1,2,3,4,5  # Monday to Friday

# Admin Settings
ADMIN_PASSWORD=your_admin_password
ADMIN_PHONE_NUMBERS=+54911234567,+54921234567
```

### Airtable Schema

#### Patients Table

| Field Name   | Type      | Description              |
| ------------ | --------- | ------------------------ |
| phone_number | Phone     | WhatsApp number (unique) |
| name         | Text      | Patient full name        |
| created_at   | DateTime  | First contact date       |
| last_contact | DateTime  | Last message received    |
| status       | Select    | active, blocked, etc.    |
| notes        | Long text | Additional info          |

#### Appointments Table

| Field Name       | Type      | Description              |
| ---------------- | --------- | ------------------------ |
| patient          | Link      | Link to Patients table   |
| service_type     | Select    | Type of dental service   |
| appointment_date | DateTime  | Date and time            |
| status           | Select    | pending, confirmed, etc. |
| google_event_id  | Text      | Google Calendar event ID |
| created_at       | DateTime  | Booking timestamp        |
| reminder_sent    | Checkbox  | 24h reminder status      |
| notes            | Long text | Special requirements     |

## 💬 Conversation Flow

### 1. Initial Contact

```
User: "Hola"
Bot: "¡Hola! 👋 Soy el asistente virtual de Clínica Dental.

¿En qué te puedo ayudar?

📅 Sacar turno
ℹ️ Información de la clínica
📞 Hablar con una persona"
```

### 2. Booking Process

```
User: "Quiero sacar turno"
Bot: "Perfecto, te ayudo a sacar un turno. ¿Cómo te llamás?"

User: "Juan Pérez"
Bot: "Hola Juan, ¿qué tipo de consulta necesitás?
1️⃣ Consulta general
2️⃣ Limpieza dental..."

User: "1"
Bot: "¿Qué día te viene bien? Podés escribir:
• Hoy • Mañana • Esta semana..."

User: "Mañana"
Bot: "Para Consulta general el Jueves 23/11, tengo estos horarios:
1️⃣ 09:00
2️⃣ 14:30..."

User: "1"
Bot: "¡Perfecto! ✅ Te confirmé el turno:
👤 Paciente: Juan Pérez
📋 Servicio: Consulta general
📅 Fecha: Jueves 23/11
⏰ Horario: 09:00"
```

## 🔧 API Integrations

### Google Calendar

- **Real-time Availability**: Checks existing appointments
- **Automatic Booking**: Creates calendar events
- **Conflict Prevention**: Avoids double-bookings
- **Timezone Support**: Argentina/Buenos Aires

### Airtable Database

- **Patient Management**: Create/update patient records
- **Appointment Tracking**: Store all booking details
- **Message History**: Log all conversations
- **Reporting Data**: Generate admin insights

## 📊 Admin Commands

### Daily Overview

```
Admin: "/today"
Bot: "📊 TURNOS DE HOY - Jueves 23/11/2023

✅ Confirmados: 5
⏰ Pendientes: 2
❌ Cancelados: 1

📋 Detalle:
✅ 09:00 - Consulta general
✅ 10:30 - Limpieza dental..."
```

### Weekly Overview

```
Admin: "/week"
Bot: "📊 TURNOS DE LA SEMANA - 20/11 - 26/11

📅 Lunes 20/11
✅ 09:00 - Consulta general
✅ 14:30 - Ortodoncia

📅 Martes 21/11
✅ 10:00 - Limpieza dental..."
```

## 🔔 Reminder System

### Automated Reminders (24h advance)

```
Bot: "🔔 Recordatorio de turno

Hola Juan,

Te recordamos que tenés turno mañana:
📅 Jueves 23/11/2023 a las 09:00
🦷 Servicio: Consulta general

📍 Av. Corrientes 1234, CABA

¡Te esperamos! 😊"
```

### Scheduling

- **Hourly Checks**: Every hour for due reminders
- **Timezone Aware**: Argentina/Buenos Aires
- **Duplicate Prevention**: Tracks sent reminders
- **Error Handling**: Logs failed deliveries

## 🛠️ Development

### Project Structure

```
src/
├── index.js                 # Application entry point
├── config/index.js         # Configuration management
├── bot/whatsapp-client.js  # WhatsApp integration
├── services/
│   ├── session-manager.js  # Conversation state
│   ├── intent-classifier.js # NLP and intent detection
│   ├── message-handler.js  # Business logic router
│   ├── response-generator.js # Spanish responses
│   ├── airtable.js        # Database operations
│   ├── google-calendar.js # Calendar integration
│   └── scheduler.js       # Reminder system
└── utils/
    └── logger.js          # Logging utilities
```

### Key Design Principles

#### Functional Programming

- **Pure Functions** for intent classification
- **Immutable State** with session updates
- **Higher-Order Functions** for message processing
- **No Classes** - only functions and modules

#### ES6 Modules

```javascript
// ✅ Good - ES6 import/export
import { processMessage } from './message-handler.js'
export const classifyIntent = (text) => {
  /* ... */
}

// ❌ Avoid - CommonJS
const { processMessage } = require('./message-handler')
module.exports = { classifyIntent }
```

#### Error Handling

```javascript
// Graceful degradation with user-friendly messages
try {
  await processBooking(session)
} catch (error) {
  logger.error('Booking failed:', error)
  return getErrorMessage()
}
```

### Available Scripts

```bash
npm start          # Production mode
npm run dev        # Development with nodemon
npm test           # Run test suite
```

## 📋 Testing

### Manual Testing Scenarios

1. **Booking Flow**

   - New patient booking
   - Returning patient booking
   - Invalid inputs handling
   - Time slot conflicts

2. **Information Requests**

   - Clinic hours inquiry
   - Services information
   - Location details
   - Price inquiries

3. **Admin Features**

   - Daily reports
   - Weekly overviews
   - Authentication

4. **Error Scenarios**
   - Network failures
   - API timeouts
   - Invalid calendar access
   - Database connection issues

## 🚨 Troubleshooting

### Common Issues

#### WhatsApp Connection

```bash
# Clear session data
rm -rf .wwebjs_auth/
rm -rf .wwebjs_cache/
npm start
```

#### Calendar API Errors

```bash
# Verify credentials
echo $GOOGLE_CLIENT_ID
echo $GOOGLE_CLIENT_SECRET
# Check refresh token validity
```

#### Airtable Connection

```bash
# Test API connection
curl -H "Authorization: Bearer $AIRTABLE_API_KEY" \
     "https://api.airtable.com/v0/$AIRTABLE_BASE_ID/Patients?maxRecords=1"
```

### Logs and Monitoring

- **Application Logs**: Console output with timestamps
- **Message History**: Stored in Airtable Messages table
- **Error Tracking**: Detailed error logging with context
- **Health Checks**: Periodic scheduler health verification

## 🔒 Security Considerations

### Data Protection

- **Environment Variables** for all credentials
- **No Hardcoded Secrets** in code
- **Input Validation** for all user inputs
- **SQL Injection Prevention** via Airtable API

### Access Control

- **Admin Authentication** via phone number whitelist
- **Session Timeout** prevents unauthorized access
- **Rate Limiting** protection against spam

### Privacy

- **GDPR Compliance** considerations
- **Message Encryption** via WhatsApp
- **Data Retention** policies configurable
- **Patient Consent** implicit in usage

## 📈 Scalability & Performance

### Current Limitations

- **In-Memory Sessions**: Lost on restart
- **Single Instance**: No load balancing
- **File-Based Auth**: WhatsApp session storage

### Scaling Strategies

- **Redis Sessions**: Persistent session storage
- **Database Optimization**: Connection pooling
- **Load Balancing**: Multiple bot instances
- **Message Queuing**: Handle high volume

## 🤝 Contributing

### Code Style

- **ES6 Modules** only
- **Functional Programming** approach
- **Spanish Comments** for domain logic
- **English Comments** for technical details

### Development Workflow

1. Fork repository
2. Create feature branch
3. Follow existing patterns
4. Add tests for new features
5. Submit pull request

## 📝 License

MIT License - see LICENSE file for details.

## 📞 Support

For technical support or questions:

- **Email**: support@clinicadental.com.ar
- **Phone**: +54 911 234567
- **Documentation**: See inline code comments
- **Issues**: GitHub Issues for bug reports

---

Built with ❤️ for dental clinics worldwide 🦷
# dental-clinic-chatbot
