# Users

| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| email    | string |   Not null, unique|
| username | string |    Not null, unique |
| password_digest | string |   Not null |
| session_token | string |Not null, unique |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |

* Index on username, unique:true
* Index on email, unique:true
* Index on session_token, :unique:true

# Shows
| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| name | string |   Not null|
| description | string |   Not null, unique|
| address | string | Not null, unique |
| city | string | Not null, unique |
| zip | int |   Not null |
| phone_n | int | Not null, unique |
| category | string | Not null |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |
* Index on location, unique:true

# Bookings
| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| show_id    | int |  Foreign Key, Not null, unique|
| location | string |    Not null, unique |
| reserver_id | int |  Foreign Key, Not null |
| time | time |   Not null |
| date | date |   Not null |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |

* Show_id references shows
* Reserver_id references users
* Index on [:date, :time], unique:true

# Reviews
| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| body    | string |   Not null, unique|
| writer_id | int |   Foreign Key, Not null |
| show_id | int |  Foreign Key, Not null |
| stars | int |   Not null |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |
* Writer_id references users
* Show_id references show
* Index on [:writer, :show_id], unique:true

# Favorites
| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| show_id| int |  Foreign Key,  Not null |
| user_id | int |   Foreign Key, Not null |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |
* Show_id references shows
* User_id references users
* Index on [:show_id, user_id] unique:true
