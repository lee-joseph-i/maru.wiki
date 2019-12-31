In Progress...
## Users

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## Projects

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `TBD` | TBD | TBD |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Tasks
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `TBD` | TBD | TBD |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Teams (???)
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key|
| `TBD` | TBD | TBD |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |