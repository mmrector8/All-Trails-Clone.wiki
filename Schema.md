
## `users` 
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |

* has_many reviews

## `hikes`
| column_name | data_type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| park_id     | bigint    | not null, foreign key, indexed, unique |
| hike_name   | string    | not null, indexed, unique w/ park      |
| state       | string    | not null                               |
| city        | string    | not null                               |
| county      | string    | not null                               |
| latitude    | float     | not null                               |
| longitude   | float     | not null                               |
| zipcode     | integer   | not null                               |
| difficulty  | string    | not null                               |
| duration    | int       | not null                               |
| est_time    | int       | not null                               |

* Foreign keys to park table
* belongs_to park
* has_many reviews

## `parks`
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| park_name   | string    | not null, indexed, unique      |
| state       | string    | not null                       |
| city        | string    | not null                       |
| county      | string    | not null                       |
| latitude    | integer   | not null                       |
| longitude   | integer   | not null                       |
| zipcode     | integer   | not null                       |

* has_many hikes
* has_many reviews through hikes

## `reviews`
| column_name | data_type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| park_id     | bigint    | not null, foreign key, indexed, unique |
| reviewer_id | bigint    | not null, foreign key, indexed unique  |
| content     | textarea  | not null                               |
| diff_rating | string    | not null                               |
| enjoyment   | int       | not null                               |
| date_posted | date      | not null                               |
* belongs_to reviewer (user)
* belongs_to park