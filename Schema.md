## users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| email           | string    | not null, indexed, unique|
| username        | string    |                       |
| phone_number    | integer   |                       |
| password_digest | string    |   not null            |
| session_token   | string    |not null, indexed, unique|
| created_at      | datetime  | not null                      |
| updated_at      | datetime  |  not null                     |

* index on email, unique: true
* index on session_token, unique: true

## expenses

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| description   | string    |                       |
| total_expense | integer   | not null              |
| creator_id    | string    | not null, indexed,foreign key |
| create_date   | date      | not null                      |
| group        | string    |                        |

* creator_id references users
* index on creator_id 

## split info

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| expense_id    | integer   | not null, indexed, foreign key |
| user_id       | string    | not null, indexed, foreign key |
| owe_amount    | integer   | not null              |
| comment       | text      |                       |
  
* user_id references users
* expense_id references expense
* index on [:expense_id, :user_id], unique: true

## friendship

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id | integer   | not null, primary key |
| user1_id      | integer   | not null, foreign key |
| user2_id      | integer   | not null, foreign key |    

* user1_id references users
* user2_id references users
* index on [:user1_id, :user2_id], unique: true    