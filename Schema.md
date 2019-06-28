# **Database Schema**

## **`workspaces`**

| column name       | data type | details                   |
|:------------------|:----------|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `description`     | text      | allow_nil                 |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## **`users`**

| column name       | data type | details                        |
|:------------------|:----------|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `workspace_id` references `workspaces`
* `user_id` references `workspaces`


## **`workspaces_users (join table)`**

| column name       | data type | details                        |
|:------------------|:----------|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `workspace_id`    | integer   | not null, indexed, foreign_key |
| `user_id`         | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `workspace_id`
* index on `user_id`

## **`projects`**

| column name       | data type | details                        |
|:------------------|:----------|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign_key |
| `workspace_id`    | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `user_id`
* index on `workspace_id`
* `user_id` references `users(owner)`
* `workspace_id` references `workspaces`
* `projects` references `members` through `workspaces`

## **`tasks`**

| column name       | data type | details                        |
|:------------------|:----------|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | allow_nil                      |
| `description`     | text      | allow_nil                      |
| `due_date`        | date      | allow_nil                      |
| `user_id`         | integer   | not null, indexed, foreign_key |
| `project_id`      | integer   | allow_nil, foreign_key         |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `user_id`
* `user_id` references `users(author)`
* `project_id` references `projects`

