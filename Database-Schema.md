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

### Drinks
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| title       | varchar(100) | not null, unique      |
| content     | text         |                       |
| drinkImg    | text         |                       |
| userId      | integer      | not null, foreign key |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Reviews
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| rating      | integer      | not null              |
| content     | text         |                       |
| userId      | integer      | not null, foreign key |
| drinkId     | integer      | not null, foreign key |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |