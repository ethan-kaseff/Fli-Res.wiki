# **Database Schema**

## `Users`

| column name      | data type       | details                   |
|------------------|-----------------|---------------------------|
| id               | integer         | not null, primary key     |
| username         | string          | not null                  |
| first_name       | string          | not null                  |
| last_name        | string          | not null                  |
| email            | string          | not null, unique          |
| hashed_password  | string.binary   | not null                  |
| created_at       | datetime        | not null                  |
| updated_at       | datetime        | not null                  |

## `Planes`

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| name               | string    | not null, unique      |
| description        | string    | not null.             |
| category_id        | integer   | not null, foreign key |
| year_built         | string    | not null              |
| refill_miles       | integer   | not null              |
| state.             | string    | not null              |
| zip_code           | integer   | not null              |
| created_at         | datetime  | not null              |
| updated_at         | datetime  | not null              |

* `category_id` references `Categories` table

## `Categories`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| description   | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

## `Pilots`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| description   | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| user_id       | integer   | not null, foreign key |
| rating        | integer   | not null              |
| plane_id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `Users` table
* `plane_id` references `Planes` table

## `Favorites`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| plane_id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_Id` references `Users` table
* `plane_Id` references `Planes` table

## `Bookings`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| user_id       | integer   | not null, foreign key |
| plane_id      | integer   | not null, foreign key |
| start_date    | datetime  | not null              |
| end_date      | datetime  | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `Users` table
* `plane_id` references `Planes` table

## `Pilot_Planes`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| pilot_id      | integer   | not null, foreign key |
| plane_id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `pilot` references `Pilots` table
* `plane_Id` references `Planes` table


