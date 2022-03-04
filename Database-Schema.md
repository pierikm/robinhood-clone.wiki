Database Schema

![Tables](https://i.ibb.co/KWnqPbM/python-project-db-schema-2.png)

# Users
|   column name   |  datatype |        details        |
|:---------------:|:---------:|:---------------------:|
|        id       |    int    | not null, primary key |
|    first_name   |  varchar  |        not null       |
|    last_name    |  varchar  |        not null       |
|      email      |  varchar  |    not null, unique   |
| hashed_password |  varchar  |        not null       |
|   buying_power  |  decimal  |                       |
|    createdAt    | timestamp |        not null       |
|    updatedAt    | timestamp |        not null       |

# Assets
| column name |  datatype |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |    int    | not null, primary key |
|   user_id   |    int    | not null, foreign key |
|     name    |  varchar  |    not null, unique   |
|    symbol   |  varchar  |    not null, unique   |
|    count    |    int    |        not null       |
|  createdAt  | timestamp |        not null       |
|  updatedAt  | timestamp |        not null       |
* `user_id` references `Users.id`

# Watchlists
| column name |  datatype |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |    int    | not null, primary key |
|   user_id   |    int    | not null, foreign key |
|     name    |  varchar  |    not null, unique   |
|  createdAt  | timestamp |        not null       |
|  updatedAt  | timestamp |        not null       |
* `user_id` references `Users.id`

# Watchlists_Stocks
|  column name |  datatype |        details        |
|:------------:|:---------:|:---------------------:|
|      id      |    int    | not null, primary key |
| watchlist_id |    int    | not null, foreign key |
|     name     |  varchar  |    not null, unique   |
|    symbol    |  varchar  |    not null, unique   |
|   createdAt  | timestamp |        not null       |
|   updatedAt  | timestamp |        not null       |
* `watchlist_id` references `Watchlists.id`

# Banks
| column name |  datatype |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |    int    | not null, primary key |
|     name    |  varchar  |    not null, unique   |
|     url     |  varchar  |    not null, unique   |
|  createdAt  | timestamp |        not null       |
|  updatedAt  | timestamp |        not null       |

# Linked_Accounts
|   column name  |  datatype |        details        |
|:--------------:|:---------:|:---------------------:|
|       id       |    int    | not null, primary key |
|     user_id    |    int    | not null, foreign key |
|     bank_id    |    int    | not null, foreign key |
|      name      |  varchar  |    not null, unique   |
| account_number |  varchar  |    not null, unique   |
|    createdAt   | timestamp |        not null       |
|    updatedAt   | timestamp |        not null       |
* Join table for Users and Banks
* `user_id` references `Users.id`
* `bank_id` references `Banks.id`
