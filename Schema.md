## `users`

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `users` will have a `profile_picture` handled by ActiveStorage and AWS hosting
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `projects`

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `name` | string | not null, indexed, unique |
| `description` | text |  |
| `owner_id` | integer | indexed, foreign key |
| `creator_id` | integer | foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `name, unique: true`
* index on `owner_id`
* index on `creator_id`
* `owner_id` references `users`
* `creator_id` references `users`

## `sections`

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `name` | string | not null |
| `project_id` | integer | indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `project_id`
* `project_id` references `projects`

## `tasks`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `title` | string | not null, indexed, unique |
| `body` | text | |
| `assignee_id` | integer | indexed, foreign key |
| `creator_id` | integer | foreign key |
| `project_id` | integer | indexed, foreign key |
| `section_id` | integer | indexed, foreign key |
| `complete` | boolean | not null, default: false |
| `due_date` | datetime | indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title, unique: true`
* index on `complete`
* index on `due_date`
* index on `assignee_id`
* index on `project_id`
* index on `section_id`
* `assignee_id` references `users`
* `creator_id` references `users`
* `project_id` references `projects`
* `section_id` references `sections`

## `teams`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `team_name` | string | not null, indexed, unique |
| `description` | text |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `team_name, unique: true`

## `teamMemberships`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `user_id` | integer | foreign key |
| `team_id` | integer | foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `team_id` references `teams`