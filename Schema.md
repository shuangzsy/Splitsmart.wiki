## users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| email           | string    | not null, indexed, unique|
| username        | string    | not null              |
| phone_number    | string   |                       |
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
| description   | text    | not null                      |
| total_expense | integer   | not null              |
| creator_id    | string    | not null, indexed,foreign key |
| create_date   | date      | not null                      |
| group_id        | integer |                        |
| settled      | boolean   |not null|
| created_at      | datetime  | not null                      |
| updated_at      | datetime  |  not null                     |

* creator_id references users
* index on creator_id
* group_id references group 

## group
| column name | data type | details               |
|-------------|-----------|-----------------------|
| group_id    | integer   | not null, primary key |
| group_name  | integer   | not nul |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* group_id references expenses
* index on group_id

## split

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| expense_id    | integer   | not null, indexed, foreign key |
| user_id       | string    | not null, indexed, foreign key |
| owe_amount    | integer   | not null              |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  |  not null                     |
  
* user_id references users
* expense_id references expense
* index on [:expense_id, :user_id], unique: true

## Comment

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id      | integer   | not null, primary key |
| expense_id    | integer   | not null, indexed, foreign key |
| author_id   | integer      | not null, indexed, foreign key|
| comment_details     | text         | not null                      |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  |  not null                     |

* split_id references split
* author_id references user

## friendship

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id | integer   | not null, primary key |
| user1_id      | integer   | not null, foreign key |
| user2_id      | integer   | not null, foreign key |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  |  not null                     |    

* user1_id references users
* user2_id references users
* index on [:user1_id, :user2_id], unique: true    