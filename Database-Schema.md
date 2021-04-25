### Users
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| username    | varchar(50)  | not null, unique      |
| email       | varchar(255) | not null, unique      |
| userBio     | text         |                       |
| userImg     | text         |                       |
| hashedPW    | bytea        | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |