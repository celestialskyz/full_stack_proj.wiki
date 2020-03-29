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

# Shows
| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| description    | string |   Not null, unique|
| location | string |    Not null, unique |
| category | string |   Not null |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |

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

# Favorites
| Column name | Data type | Details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| show_id| int |  Foreign Key,  Not null |
| user_id | int |   Foreign Key, Not null |
| created_at | datetime | Not null |
| updated_at | datetime | Not null |