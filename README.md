# Binance Clone

A full-featured cryptocurrency trading platform similar to Binance.

## Requirements
- Frontend: React.js, responsive, user dashboard, real-time crypto price charts (TradingView/CoinGecko API)
- Backend: Node.js, Express, user auth (JWT, 2FA, KYC placeholders), wallet management, order matching engine, deposit/withdraw simulation
- Secure registration/login
- Basic trading: market, limit, stop-limit orders
- Organized frontend/backend structure
- Security best practices (input validation, encryption, HTTPS recommendations)

## Setup
### Frontend
1. Navigate to the frontend directory.
2. Run `npm install` to install dependencies.
3. Run `npm start` to start the development server.

### Backend
1. Navigate to the backend directory.
2. Run `npm install` to install dependencies.
3. Set environment variables as needed.
4. Run `node server.js` to start the server.

## Environment Variables
- `JWT_SECRET`: Secret key for JWT authentication.
- `DATABASE_URL`: URL for database connection.

## Usage
This project provides a scaffolded structure for building a cryptocurrency trading platform. Follow the instructions in the frontend and backend sections to get started.

## Security Best Practices
- Always validate user input.
- Use HTTPS for secure connections.
- Encrypt sensitive data before storing it in the database.

## License
This project is licensed under the MIT License.