# Database Schema

## Picture
![TradeToad-schema](https://github.com/user-attachments/assets/c97bcc55-1980-433c-86e2-51555f3bb293)


## SQL SIMPLIFIED

Table users {
  id integer [primary key]
  firstName varchar
  lastName varchar
  email varchar
  password varchar
  credit_card integer
  created_at timestamp
  updated_at timestamp
}

Table stocks {
  id integer [primary key]
  name varchar
  price decimal
  market_cap decimal
  created_at timestamp
  updated_at timestamp
}

Table portfolio {
  id integer [primary key]
  user_id integer
  stock_id integer
  total_cash decimal
  available_cash decimal
  created_at timestamp
  updated_at timestamp
}

Table watchlist {
  id integer [primary key]
  user_id integer
  stock_id integer
  created_at timestamp
  updated_at timestamp
}

Table transactions {
  id integer [primary key]
  user_id integer
  stock_id integer
  shares decimal
  price_bought decimal
  price_sold decimal
  created_at timestamp
  updated_at timestamp
}

Ref: "users"."id" - "portfolio"."user_id"

Ref: "portfolio"."stock_id" <> "stocks"."id"

Ref: "users"."id" - "watchlist"."user_id"

Ref: "watchlist"."stock_id" < "stocks"."id"

Ref: "transactions"."user_id" > "users"."id"

Ref: "transactions"."stock_id" - "stocks"."id"


# END OF WIKI PAGE