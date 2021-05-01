## [🍹 View the delightfully colorful version here🍹](https://drawsql.app/jemcodes/diagrams/gin-and-tonnies-schema)

## Current Features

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

---

## Future Features

### Venues
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| venueName   | varchar(100) | not null, unique      |
| venueBio    | text         |                       |
| venueImg    | text         | not null              |
| userId      | integer      | not null, foreign key |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### Badges
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| badgeName   | varchar(50)  | not null, unique      |
| badgeImg    | text         | not null              |
| badgeContent| text         | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |

### UserBadges
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| userId      | integer      | not null, foreign key |
| badgeId     | integer      | not null, foreign key |
| createdAt   | timestamp    | not null              |
| updatedAt   | timestamp    | not null              |