| Column name | Data type | details
| ------------- |:-------------:| -----:|
| Id | int | Not null, primary key, unique
| email    | string |   Not null, unique|
| username | string |    Not null, unique |
| password_digest | string |   Not null |
| session_token | string |Not null, unique |
| created_at | datetime | Not null |
| updated_at | datetime | Not null