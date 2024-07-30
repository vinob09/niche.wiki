![niche-schema](https://github.com/user-attachments/assets/17e53501-2fcd-4781-9023-754ea074b3b6)
[DB Schema Link](https://dbdiagram.io/d/niche-66a3175f8b4bb5230e656b97)

## `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| first_name        | string    | not null                  |
| last_name         | string    | not null                  |
| username          | string    | not null, unique          |
| email             | string    | not null, unique          |
| hashed_password   | string    | not null                  |
| created_at        | timestampz| not null                  |
| updated_at        | timestampz| not null                  |

* `Users` has many `Products` associations
* `Users` has many `ShoppingCartItems` associations
* `Users` has many `Favorites` associations
* `Users` has many `Reviews` associations
* `Users` has many `PastOrders` associations

## `Products`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| seller_id   | integer   | not null, foreign key |
| category_id | integer   | not null, foreign key |
| name        | string    | not null              |
| description | string    | not null              |
| price       | decimal   | not null              |
| created_at  | timestampz| not null              |
| updated_at  | timestampz| not null              |

* `seller_id` references `Users` table
* `category_id` references `Categories` table
* `Products` has many `ShoppingCartItems` associations
* `Products` has many `ProductImages` associations
* `Products` has many `Favorites` associations
* `Products` has many `Reviews` associations
* `Products` has many `OrderItems` associations

## `ProductImages`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null, foreign key |
| url         | string    | not null              |
| created_at  | timestampz| not null              |
| updated_at  | timestampz| not null              |

* `product_id` references `Products` table

## `Categories`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| category_name | string    | not null              |
| created_at    | timestampz| not null              |
| updated_at    | timestampz| not null              |

* `Categories` has many `Products` associations

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| product_id    | integer   | not null, foreign key |
| review        | string    | not null              |
| star_rating   | integer   | not null              |
| created_at    | timestampz| not null              |
| updated_at    | timestampz| not null              |

* `user_id` references `Users` table
* `product_id` references `Products` table

## `ShoppingCartItems`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| quantity      | integer   | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `user_id` references `Users` table
* `product_id` references `Products` table

## `OrderItems`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| order_id      | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| quantity      | integer   | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `order_id` references `PastOrders` table
* `product_id` references `Products` table

## `Favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `user_id` references `Users` table
* `product_id` references `Products` table

## `PastOrders`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| purchaser_id  | integer   | not null, foreign key          |
| total         | decimal   | not null                       |
| purchase_date | datetime  | not null                       |
| has_reviewed  | boolean   | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `purchaser_id` references `Users` table

