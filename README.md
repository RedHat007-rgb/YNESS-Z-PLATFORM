<<<<<<< HEAD
BACKEND_PRUBING_COMMAND=pnpm turbo prune --docker --scope=backend --out-dir=./out

Design Users table: id, email, password_hash, profile_data, created_at, updated_at

Design Orders table: id, user_id, symbol, type, side, quantity, price, status, timestamps

Design Portfolios table: id, user_id, name, total_value, cash_balance

Design Positions table: id, portfolio_id, symbol, quantity, average_cost, market_value

Design MarketData table: id, symbol, price, volume, bid, ask, timestamp, exchange

Plan foreign key relationships and cascading deletes

Design indexes on frequently queried columns (user_id, symbol, timestamp)
=======
BACKEND_PRUNING_COMMAND=pnpm turbo prune --docker --scope=backend --out-dir=./out
>>>>>>> 9c73d45b0ef10a86fc6b871c629d3b2a1d97346c
