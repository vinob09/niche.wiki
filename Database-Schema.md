![niche-schema](https://github.com/user-attachments/assets/a5b6851b-0d70-4fca-82bf-a0c72c7b2888)

## `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| first_name        | string    | not null                  |
| last_name         | string    | not null                  |
| username          | string    | not null, unique          |
| email             | string    | not null, unique          |
| hashed_password   | string    | not null                  |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

* `Users` has many `Products` associations
* `Users` has many `ShoppingCart` associations
* `Users` has many `Favorites` associations
* `Users` has many `Reviews` associations
* **Bonus**: `Users` has many `BonusPastOrders` associations

## `Products`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| seller_id   | integer   | not null, foreign key |
| name        | string    | not null              |
| description | string    | not null              |
| price       | decimal   | not null              |
| category    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `seller_id` references `Users` table
* `Products` has many `ShoppingCart` associations
* `Products` has many `Favorites` associations
* `Products` has many `Reviews` associations
* **Bonus**: `Products` has many `BonusPastOrders` associations

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| product_id    | integer   | not null, foreign key |
| review        | string    | not null              |
| star_rating   | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `Users` table
* `product_id` references `Products` table

## `ShoppingCart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| name          | string    | not null                       |
| price         | decimal   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `Users` table
* `product_id` references `Products` table

## `Favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| name          | string    | not null                       |
| star_rating   | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `Users` table
* `product_id` references `Products` table

## **Bonus** `BonusPastOrders`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| name          | string    | not null                       |
| price         | decimal   | not null                       |
| purchase_date | datetime  | not null                       |
| has_reviewed  | boolean   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `Users` table
* `product_id` references `Products` table
