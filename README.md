# Stock Trading Platform

A full-stack stock trading platform with frontend, backend, and dashboard components.

## Project Structure

- **backend** - Node.js/Express API server with MongoDB
- **frontend** - React landing page and user interface
- **dashboard** - React trading dashboard with Material-UI

## Quick Start

### Install Dependencies

```bash
npm run install-all
```

### Run Development Servers

**Run Backend + Frontend:**
```bash
npm run dev
```

**Run All Three (Backend + Frontend + Dashboard):**
```bash
npm run dev-all
```

### Run Individual Components

**Backend only (Port 3002):**
```bash
npm run backend
```

**Frontend only (Port 3000):**
```bash
npm run frontend
```

**Dashboard only (Port 3000):**
```bash
npm run dashboard
```

## Ports

- Backend API: `http://localhost:3002`
- Frontend: `http://localhost:3000`
- Dashboard: `http://localhost:3001` (if running alongside frontend)

## API Endpoints

- `GET /allHoldings` - Get all stock holdings
- `GET /allPositions` - Get all trading positions
- `POST /newOrder` - Place a new order

## Environment Variables

Backend requires a `.env` file with:
```
MONGO_URL=your_mongodb_connection_string
PORT=3002
```

## Technologies Used

### Backend
- Express.js
- MongoDB with Mongoose
- Passport.js for authentication
- CORS enabled

### Frontend
- React 19
- React Router
- Axios

### Dashboard
- React 19
- Material-UI
- Chart.js for data visualization
