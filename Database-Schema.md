# Database Schema
https://dbdiagram.io/d/trade_toad-67ec81ab4f7afba184028688
## Picture
![image](https://github.com/user-attachments/assets/f2452db9-80d1-4212-93a1-ab98c9be4978)



## SQL SIMPLIFIED

Table users {
  id integer [primary key]
  firstName varchar
  lastName varchar
  username varchar
  email varchar
  password varchar
  created_at timestamp
  updated_at timestamp
}

Table stocks {
  id integer [primary key]
  symbol varchar
  company varchar
  market_cap integer
  created_at timestamp
  updated_at timestamp
}

Table stock_prices {
  id integer [primary key]
  stock_id integer
  date_from varchar
  date_to varchar
  open decimal
  high decimal
  low decimal
  close decimal
  adjusted_close decimal
  volume integer
  created_at timestamp
  updated_at timestamp
}

Table cryptos {
  id integer [primary key]
  symbol varchar
  company varchar
  market_cap integer
  created_at timestamp
  updated_at timestamp
}

Table crypto_prices {
  id integer [primary key]
  crypto_id integer
  date_from varchar
  date_to varchar
  open decimal
  high decimal
  low decimal
  close decimal
  adjusted_close decimal
  volume integer
  created_at timestamp
  updated_at timestamp
}

Table portfolios {
  id integer [primary key]
  user_id integer
  total_cash decimal
  available_cash decimal
  created_at timestamp
  updated_at timestamp
}

Table portfolio_stocks {
  id integer [primary key]
  portfolio_id integer
  stock_id integer
  quantity decimal
  created_at timestamp
  updated_at timestamp
}

Table portfolio_cryptos {
  id integer [primary key]
  portfolio_id integer
  crypto_id integer
  quantity decimal
  created_at timestamp
  updated_at timestamp
}

Table watchlists {
  id integer [primary key]
  user_id integer
  created_at timestamp
  updated_at timestamp
}

Table watchlist_stocks {
  id integer [primary key]
  watchlist_id integer
  stock_id integer
  created_at timestamp
  updated_at timestamp
}

Table watchlist_cryptos {
  id integer [primary key]
  watchlist_id integer
  crypto_id integer
  created_at timestamp
  updated_at timestamp
}

Table crypto_transactions {
  id integer [primary key]
  user_id integer
  crypto_id integer
  shares decimal
  price decimal
  action varchar
  created_at timestamp
  updated_at timestamp
}

Table stock_transactions {
  id integer [primary key]
  user_id integer
  stock_id integer
  shares decimal
  price decimal
  action varchar
  created_at timestamp
  updated_at timestamp
}

Table creditcards {
  id integer [primary key]
  user_id integer
  customer_name string
  cc_number string
  cc_company string
  exp_date string
  cvv_code string
  created_at timestamp
  updated_at timestamp
}






Ref: "users"."id" - "portfolios"."user_id"

Ref: "users"."id" - "watchlists"."user_id"

Ref: "stock_prices"."stock_id" > "stocks"."id"

Ref: "portfolio_stocks"."portfolio_id" > "portfolios"."id"

Ref: "portfolio_stocks"."stock_id" < "stocks"."id"

Ref: "watchlists"."id" < "watchlist_cryptos"."watchlist_id"

Ref: "cryptos"."id" < "crypto_prices"."crypto_id"

Ref: "watchlist_cryptos"."crypto_id" < "cryptos"."id"

Ref: "portfolios"."id" < "portfolio_cryptos"."portfolio_id"

Ref: "portfolio_cryptos"."crypto_id" < "cryptos"."id"

Ref: "watchlist_stocks"."stock_id" < "stocks"."id"

Ref: "watchlists"."id" < "watchlist_stocks"."watchlist_id"

Ref: "users"."id" < "creditcards"."user_id"

Ref: "users"."id" < "stock_transactions"."user_id"

Ref: "users"."id" < "crypto_transactions"."user_id"

Ref: "crypto_transactions"."crypto_id" < "cryptos"."id"

Ref: "stock_transactions"."stock_id" < "stocks"."id"



# END OF WIKI PAGE