## `users`

|    **column name**   | **data type**   |             **details**           |
|------------------|-------------|---------------------------------|
| `id`               | integer     | not null, primary key         |
| `email`            | string      | not null, indexed, unique     |
| `password_digest`  | string      | not null                      |
| `session_token`    | string      | not null, indexed, unique     |
| `created_at`       | datetime    | not null                      |
| `updated_at`       | datetime    | not null                      |

* `user` has many `notes`
* `user` has many `notebooks`
* `user` has many `reminders`
* `user` has many `tags`
* index on `email`, unique: true
* index on `session_token`, unique: true

## `notes`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        |                             |
| `body`          | text          |                                |
| `user_id`       | integer       | not null, indexed, foreign key |
| `notebook_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `note` belongs to `user`
* `note` belongs to `notebook`
* `note` has many `reminders`
* `note` has many `tags`
* index on `user_id`
* index on `notebook_id`

## `notebooks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed              |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `notebook` belongs to `user`
* `notebook` has many `notes`
* index on `user_id`
* index on `[:name, :user_id]` needs to be unique


## `tags`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `tag` belongs to `user`
* index on `user_id`
* [`name`, `user_id`], unique needs to be true

## `note_tags` (Join Table)
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `tag_id`        | integer       | not null, foreign key |
| `note_id`       | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* `note_tag` belongs to `note`
* `note_tag` belongs to `tag`
* [`tag_id`, `note_id`], unique needs to be true

## `reminders`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `reminder_time` | datetime      | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `note_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `reminder` belongs to a `user`
* `reminder` belongs to a `note`
* index on `user_id`
* index on `note_id`
* [`reminder_time`, `note_id`], unique needs to be true
