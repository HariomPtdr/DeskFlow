# DeskFlow — Support Ticket Triage Board

DeskFlow is a real-time, premium full-stack support ticket triage dashboard built using the MERN (MongoDB, Express, React, Node.js) tech stack. It helps support teams manage tickets by visual priority, status, and track SLA (Service Level Agreement) deadlines dynamically with automated breach calculations.

## Key Features
- **Visual Triage Columns**: 4 distinct boards representing `Open`, `In Progress`, `Resolved`, and `Closed` ticket states.
- **Dynamic SLA Breach Calculations**: Automatically flags tickets that exceed target resolution times (Urgent: 60m, High: 240m, Medium: 1440m, Low: 4320m) computed in memory.
- **Strict Status Transitions**: Enforces unidirectional forward and single-step backward status updates.
- **Native HTML5 Drag & Drop**: Allows fluid dragging and dropping of cards between status columns. Integrates local error flashing and automatic card snapback on invalid transitions.
- **Detailed Metric Tracking**: Dynamic metrics dashboard reflecting ticket volume per state and open SLA breached counts.
- **Responsive Layout**: Designed with a high-end glassmorphism aesthetic that scales beautifully from multi-column desktop views to stacked mobile screens.

---

## File Structure

```text
/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   └── ticketController.js  # Main business logic & transition validation
│   │   ├── middleware/
│   │   │   └── errorHandler.js      # Global error mapper to JSON
│   │   ├── models/
│   │   │   └── Ticket.js            # Mongoose Schema
│   │   ├── routes/
│   │   │   └── tickets.js           # Router ordering /stats before /:id
│   │   └── utils/
│   │       └── slaUtils.js          # Derived fields (ageMinutes & slaBreached)
│   ├── server.js                    # Server startup file
│   ├── railway.json                 # Railway Nixpacks deployment config
│   ├── package.json
│   └── .env                         # Backend environment variables
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Board.jsx            # Board container grouping columns
│   │   │   ├── CreateTicketModal.jsx# Form overlay with inline/blur validation
│   │   │   ├── FilterBar.jsx        # Dropdowns and breach toggles
│   │   │   ├── StatsStrip.jsx       # Header counts and pulsing SLA alert
│   │   │   ├── TicketCard.jsx       # Custom transition triggers & drag handle
│   │   │   └── TicketColumn.jsx     # Drop handlers and card lists
│   │   ├── hooks/
│   │   │   └── useTickets.js        # State, filters, updates, failed transitions hook
│   │   ├── utils/
│   │   │   ├── api.js               # Client fetch wrappers
│   │   │   └── formatAge.js         # Minutes-to-string utility
│   │   ├── App.jsx                  # Main interface shell
│   │   ├── main.jsx
│   │   └── index.css                # Custom glassmorphism styling
│   ├── vercel.json                  # Vercel SPA deployment config
│   ├── package.json
│   └── .env                         # Frontend environment variables
│
└── README.md
```

---

## API Endpoints Reference

| Method | Endpoint | Description | Request Body / Query Params | Response Code & Output |
|:---|:---|:---|:---|:---|
| **POST** | `/api/tickets` | Create a support ticket | `{ subject, description, customerEmail, priority }` | `201` with ticket object + derived fields |
| **GET** | `/api/tickets` | Get tickets (optionally filtered) | `?status=...&priority=...&breached=true` | `200` with filtered array of tickets |
| **GET** | `/api/tickets/stats` | Retrieve board aggregate statistics | *None* | `200` with `{ byStatus, byPriority, slaBreachedOpen }` |
| **PATCH** | `/api/tickets/:id` | Update ticket details or status | `{ status }` | `200` with updated ticket or `400` if invalid transition |
| **DELETE**| `/api/tickets/:id` | Delete ticket by ID | *None* | `200` with `{ message: "Ticket deleted" }` |

---

## Local Setup Instructions

### Prerequisites
- Node.js 18+ installed.
- Access to a MongoDB Atlas cluster or a running local MongoDB instance.

### 1. Backend Configuration
1. Open a terminal and navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Copy the `.env` template or customize the existing `.env` file with your connection strings:
   ```env
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.example.mongodb.net/deskflow
   PORT=5000
   CORS_ORIGIN=*
   ```
3. Start the backend developer server:
   ```bash
   npm run dev
   ```
   *The console should print `MongoDB connected` and `Server running on port 5000` once successful.*

### 2. Frontend Configuration
1. In a separate terminal tab, navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Setup the client-side `.env` file pointing to your local server:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```
3. Boot up the Vite developer server:
   ```bash
   npm run dev
   ```
4. Click on the printed local URL (e.g., `http://localhost:5173`) to launch DeskFlow!

---

## Deployment Links

When deploying to production environments:

- **Frontend Deployment (Vercel)**: [Insert Deployed URL Here]
- **Backend Deployment (Railway)**: [Insert Deployed URL Here]
