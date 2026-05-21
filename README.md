# LedgerMind Backend - API Documentation

## Overview
LedgerMind is an AI-powered financial assistant for African SMBs (Small and Medium Businesses). This backend service provides transaction management, categorization, forecasting, insights, and credit scoring.

## Setup Instructions

### Prerequisites
- Node.js (v16+)
- PostgreSQL (v12+)
- npm or yarn

### Installation

1. **Clone and navigate to backend directory**
   ```bash
   cd backend
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your database and service credentials:
   ```env
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=ledgermind_db
   DB_USER=postgres
   DB_PASSWORD=your_password
   JWT_SECRET=your_secret_key
   ```

3. **Create database**
   ```bash
   createdb ledgermind_db
   ```

4. **Run migrations**
   ```bash
   npm run migrate
   ```

5. **Seed sample data (optional)**
   ```bash
   npm run seed
   ```

6. **Start the server**
   ```bash
   npm run dev  # Development with auto-reload
   npm start    # Production
   ```

The API will be available at `http://localhost:5000`

## API Endpoints

### Authentication

#### Register User
```
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password",
  "firstName": "John",
  "lastName": "Doe",
  "businessName": "John's Shop",
  "businessType": "retail",
  "phoneNumber": "+2348012345678"
}

Response: 201 Created
{
  "message": "User created successfully",
  "user": { "id": "...", "email": "..." },
  "token": "jwt_token..."
}
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password"
}

Response: 200 OK
{
  "message": "Login successful",
  "user": { "id": "...", "email": "..." },
  "token": "jwt_token..."
}
```

#### Get Profile
```
GET /api/auth/profile
Authorization: Bearer jwt_token

Response: 200 OK
{
  "user": { "id": "...", "email": "...", "businessName": "..." }
}
```

### Transactions

#### Create Transaction
```
POST /api/transactions/create
Authorization: Bearer jwt_token
Content-Type: application/json

{
  "amount": 5000,
  "type": "expense",
  "description": "Petrol for delivery",
  "transactionDate": "2024-01-15",
  "paymentMethod": "cash",
  "category": "Fuel & Diesel"
}

Response: 201 Created
{
  "message": "Transaction created",
  "transaction": { "id": "...", "amount": 5000, ... }
}
```

#### Get Transactions
```
GET /api/transactions/list?startDate=2024-01-01&endDate=2024-01-31&type=expense&limit=50
Authorization: Bearer jwt_token

Response: 200 OK
{
  "transactions": [
    { "id": "...", "amount": 5000, "type": "expense", ... }
  ]
}
```

#### Import CSV
```
POST /api/transactions/import/csv
Authorization: Bearer jwt_token
Content-Type: multipart/form-data

[Upload CSV file with columns: date, type, amount, description, category, payment_method, source]

Response: 200 OK
{
  "message": "CSV imported",
  "imported": 50,
  "errors": [],
  "transactions": [...]
}
```

#### Get Sample CSV
```
GET /api/transactions/sample/csv
```

### Dashboard

#### Get Dashboard Overview
```
GET /api/dashboard/overview
Authorization: Bearer jwt_token

Response: 200 OK
{
  "period": "last_30_days",
  "summary": {
    "totalIncome": 500000,
    "totalExpenses": 100000,
    "netProfit": 400000,
    "transactionCount": 45
  },
  "categoryBreakdown": [...]
}
```

#### Get Monthly Report
```
GET /api/dashboard/monthly-report?month=1&year=2024
Authorization: Bearer jwt_token
```

### Forecasting

#### Generate Forecast
```
POST /api/forecasts/generate
Authorization: Bearer jwt_token
Content-Type: application/json

{
  "periodDays": 30
}

Response: 200 OK
{
  "forecast": {
    "forecastedDailyBalance": { "2024-02-01": 400000, ... },
    "forecastedCashSafeDays": 28,
    "riskLevel": "low",
    "confidenceScore": 0.87
  }
}
```

#### Get Latest Forecast
```
GET /api/forecasts/latest
Authorization: Bearer jwt_token
```

### Insights

#### Generate Insights
```
POST /api/insights/generate
Authorization: Bearer jwt_token

Response: 200 OK
{
  "insights": [
    {
      "id": "...",
      "insightType": "spending_spike",
      "message": "Your spending has increased by 25% recently.",
      "priority": "high"
    }
  ]
}
```

#### Get Insights
```
GET /api/insights/list?limit=20
Authorization: Bearer jwt_token
```

### Credit Score

#### Calculate Credit Score
```
POST /api/credit-scores/calculate
Authorization: Bearer jwt_token

Response: 200 OK
{
  "creditScore": {
    "creditScore": 78,
    "scoreBreakdown": {
      "stability": 85,
      "consistency": 75,
      "ratios": 72,
      "savings": 68
    },
    "financialHealthStatus": "fair",
    "recommendations": [...]
  }
}
```

#### Get Credit Score
```
GET /api/credit-scores/score
Authorization: Bearer jwt_token
```

## Database Schema

### Users
- `id`: UUID
- `email`: varchar (unique)
- `password_hash`: varchar
- `firstName`: varchar
- `lastName`: varchar
- `businessName`: varchar
- `businessType`: varchar
- `phoneNumber`: varchar
- `country`: varchar
- `timezone`: varchar
- `createdAt`: timestamp
- `lastLogin`: timestamp

### Transactions
- `id`: UUID
- `userId`: UUID (FK)
- `amount`: decimal
- `type`: enum ('income', 'expense')
- `category`: varchar
- `description`: text
- `transactionDate`: date
- `paymentMethod`: varchar
- `source`: varchar

### Forecasts
- `id`: UUID
- `userId`: UUID (FK)
- `forecastedDailyBalance`: JSONB
- `forecastedCashSafeDays`: integer
- `riskLevel`: varchar
- `confidenceScore`: decimal
- `validUntil`: timestamp

### Insights
- `id`: UUID
- `userId`: UUID (FK)
- `insightType`: varchar
- `message`: text
- `data`: JSONB
- `priority`: varchar
- `isRead`: boolean
- `createdAt`: timestamp

### CreditScores
- `id`: UUID
- `userId`: UUID (unique FK)
- `creditScore`: decimal
- `scoreBreakdown`: JSONB
- `financialHealthStatus`: varchar
- `recommendations`: text[]
- `lastCalculated`: timestamp

## Features

### 1. Transaction Management
- Manual transaction entry
- CSV bulk import
- Automatic categorization
- Transaction history and filtering

### 2. Smart Categorization
- AI-powered category detection
- Confidence scoring
- User corrections for continuous learning
- 8 predefined categories

### 3. Financial Insights
- Spending spike detection
- Revenue trend analysis
- Category analysis
- Cash flow warnings

### 4. Forecasting
- 30-90 day cash flow prediction
- Risk level assessment
- Confidence scoring
- Safe days calculation

### 5. Credit Scoring
- Multi-factor credit assessment
- Stability analysis
- Expense ratio evaluation
- Savings behavior tracking
- Actionable recommendations

## Error Handling

All errors return appropriate HTTP status codes:

```
200 OK: Successful request
201 Created: Resource created
400 Bad Request: Invalid input
401 Unauthorized: Authentication required
404 Not Found: Resource not found
409 Conflict: Resource already exists
500 Internal Server Error: Server error
```

## Development

### Project Structure
```
backend/
├── src/
│   ├── config/       # Database and app configuration
│   ├── controllers/  # Request handlers
│   ├── models/       # Data models
│   ├── routes/       # API routes
│   ├── services/     # Business logic
│   ├── middleware/   # Express middleware
│   ├── utils/        # Utility functions
│   ├── ai/          # AI/ML services
│   └── server.js    # Main server file
├── migrations/      # Database migrations
├── package.json
├── .env.example
└── README.md
```

### Testing
```bash
npm test
npm run test:watch
```

## Deployment

### Environment Setup (Production)
- Use strong JWT_SECRET
- Set NODE_ENV=production
- Use managed PostgreSQL service
- Enable HTTPS/SSL
- Set appropriate CORS_ORIGIN
- Deploy to cloud platform (Heroku, Railway, AWS, DigitalOcean)

## Future Enhancements

- SMS transaction parsing
- WhatsApp integration
- Payment gateway integration (Paystack, Flutterwave)
- Advanced AI insights
- Tax estimation
- Multi-currency support
- Mobile app API optimization
- Real-time notifications
- Scheduled report generation

## Support

For issues and questions, please refer to the main project documentation or contact the development team.

## License

MIT License - See LICENSE file for details
