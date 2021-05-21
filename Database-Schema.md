# **Database Schema**

## `Users`

| column name     | data type | details                         |
|-----------------|-----------|---------------------------------|
| id              | integer         | not null, primary key     |
| firstName       | integer         | not null                  |
| lastName        | integer         | not null                  |
| email           | string          | not null, unique          |
| hashedPassword  | string.binary   | not null                  |
| created_at      | datetime        | not null                  |
| updated-at      | datetime        | not null                  |

## `Planes`

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| name               | string    | not null, unique      |
| description        | string    | not null.             |
| category_id        | integer   | not null, foreign key |
| pilot              | string    | not null              |
| pilot_description  | string    | not null              |
| yearBuilt          | string    | not null              |
| refillMiles        | integer   | not null              |
| created_at         | datetime  | not null              |
| updated-at         | datetime  | not null              |

* `category_id` references `Categories` table

## `Categories`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null              |
| description   | string    | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| user_Id       | integer   | not null, foreign key |
| rating        | integer   | not null              |
| plane_Id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_Id` references `Users` table
* `plane_Id` references `Planes` table

## `Favorites`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_Id       | integer   | not null, foreign key |
| plane_Id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_Id` references `Users` table
* `plane_Id` references `Planes` table

## `Bookings`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| user_Id       | integer   | not null, foreign key |
| plane_Id      | integer   | not null, foreign key |
| start_date    | datetime  | not null              |
| end_date      | datetime  | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_Id` references `Users` table
* `plane_Id` references `Planes` table