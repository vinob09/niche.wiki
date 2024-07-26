![niche-schema](https://github.com/user-attachments/assets/6afa98f2-e10c-454b-b8d1-540184b9e733)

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
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `seller_id` references `Users` table
* `category_id` references `Categories` table
* `Products` has many `ShoppingCart` associations
* `Products` has many `ProductImages` associations
* `Products` has many `Favorites` associations
* `Products` has many `Reviews` associations
* `Products` has many `PastOrders` associations

## `ProductImages`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null, foreign key |
| url         | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `product_id` references `Products` table

## `Categories`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| category_name | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `Categories` has many `Products` associations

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
| product_ids   | integer   | not null, foreign key          |
| quantity      | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `Users` table
* `product_ids` references `Products` table

## `Favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_id    | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `Users` table
* `product_id` references `Products` table

## `PastOrders`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| product_ids   | integer   | not null, foreign key          |
| cart_id       | integer   | not null, foreign key          |
| purchase_date | datetime  | not null                       |
| has_reviewed  | boolean   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `Users` table
* `product_ids` references `Products` table
* `cart_id` references `ShoppingCart` table
