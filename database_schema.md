# Database Schema

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| password    | string    | not null,                 |
| first_name  | string    | not null,                 |
| last_name   | string    | not null,                 |
| email       | string    | not null, indexed, unique |

## `cars`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | foreign key               |
| make        | string    | not null                  |
| type        | string    | not null                  |
| year        | integer   | not null                  |
| mileage     | integer   | default="new"             |
| price       | integer   | not null                  |
| color       | string    | not null                  |
| description | string    |                           |
| created_at  | datetime  | not null                  |

## `images`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| car_id      | integer   | not null, foreign key     |

## `reviews`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| car_id      | integer   | not null, foreign key     |
| review      | string    | not null                  |
| stars       | datetime  | not null                  |

## `wishlist`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| car_id      | integer   | not null, foreign key     |
| description | string    |                           |

