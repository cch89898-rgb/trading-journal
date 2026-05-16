# Trading Journal App

A comprehensive trading journal application for analyzing your trades with Interactive Brokers integration. Features include performance dashboards, detailed analytics, calendar views, and trade journaling with market condition tracking.

## Features

### 📊 Dashboard
- **Key Metrics**: Total net profit, number of trades, win rate, fees & commissions
- **P&L Charts**: Daily, weekly, and monthly cumulative P&L curves
- **Drawdown Analysis**: Track daily drawdowns
- **Open Trades**: Quick overview of active positions

### 📅 Calendar
- Monthly calendar view with daily P&L
- Weekly performance summaries
- Visual indicators for winning/losing days
- Trade count per day

### 📈 Reports
- Comprehensive statistics (Total P&L, Average Return, Win Rate, etc.)
- Time-based analysis (hourly, daily, monthly)
- Market cap range analysis with performance
- Stock price range analysis with win rates

### 📝 Journal
- Document each trade with notes and images
- Track market conditions
- Rate trade performance
- Record lessons learned and challenges faced

### 📥 CSV Import
- Direct import from Interactive Brokers CSV reports
- Automatic trade parsing and data validation
- Bulk import support

## Tech Stack

### Frontend
- **React** 18+ with TypeScript
- **Tailwind CSS** for styling
- **Recharts** for data visualization
- **Axios** for API calls

### Backend
- **Node.js** with Express
- **PostgreSQL** for database
- **Multer** for file uploads
- **CSV Parser** for IB data import
- **JWT** for authentication

## Project Structure

```
trading-journal/
├── frontend/                 # React application
│   ├── public/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   ├── types/           # TypeScript types
│   │   ├── hooks/           # Custom hooks
│   │   ├── utils/           # Utility functions
│   │   └── App.tsx
│   ├── package.json
│   └── tsconfig.json
├── backend/                  # Express API
│   ├── src/
│   │   ├── controllers/     # Route controllers
│   │   ├── models/          # Database models
│   │   ├── routes/          # API routes
│   │   ├── middleware/      # Express middleware
│   │   ├── services/        # Business logic
│   │   ├── utils/           # Utility functions
│   │   ├── types/           # TypeScript types
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
├── docs/                     # Documentation
└── docker-compose.yml       # Docker setup (optional)
```

## Getting Started

### Prerequisites
- Node.js 16+ and npm/yarn
- PostgreSQL 12+
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/cch89898-rgb/trading-journal.git
cd trading-journal
```

2. **Setup Backend**
```bash
cd backend
npm install
```

Create `.env` file:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/trading_journal
JWT_SECRET=your_secret_key_here
PORT=5000
NODE_ENV=development
```

Run migrations:
```bash
npm run migrate
```

Start backend:
```bash
npm run dev
```

3. **Setup Frontend**
```bash
cd ../frontend
npm install
```

Create `.env` file:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

Start frontend:
```bash
npm start
```

Visit `http://localhost:3000` in your browser.

## API Endpoints

### Trades
- `GET /api/trades` - Get all trades
- `POST /api/trades` - Create a trade
- `PUT /api/trades/:id` - Update a trade
- `DELETE /api/trades/:id` - Delete a trade
- `GET /api/trades/:id` - Get trade details

### Import
- `POST /api/import/csv` - Import trades from CSV
- `GET /api/import/status/:importId` - Check import status

### Analytics
- `GET /api/analytics/dashboard` - Dashboard metrics
- `GET /api/analytics/monthly/:month/:year` - Monthly stats
- `GET /api/analytics/time-analysis` - Time-based analysis
- `GET /api/analytics/price-ranges` - Price range analysis
- `GET /api/analytics/market-cap` - Market cap analysis

### Journal
- `GET /api/journal/:tradeId` - Get trade journal entry
- `POST /api/journal` - Create journal entry
- `PUT /api/journal/:id` - Update journal entry

## Database Schema

Key tables:
- **trades** - Trade records from IB
- **journal_entries** - Trade notes and analysis
- **images** - Journal entry images
- **analytics_cache** - Cached statistics

## Environment Variables

### Backend (.env)
```
DATABASE_URL=postgresql://user:password@localhost:5432/trading_journal
JWT_SECRET=your_secret_key
PORT=5000
NODE_ENV=development
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

## CSV Import Format

Supports Interactive Brokers CSV format with columns:
- Symbol
- TradeDate / Date/Time
- Buy/Sell
- Quantity
- Price
- Amount
- Commission
- NetCash

## Deployment

### Heroku
```bash
git push heroku main
```

### Docker
```bash
docker-compose up
```

### AWS/DigitalOcean
See deployment guides in `/docs`

## Contributing

Feel free to submit issues and enhancement requests!

## License

MIT

## Support

For issues and questions, please open a GitHub issue.

---

**Happy Trading!** 📈
