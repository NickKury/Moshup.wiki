# **Database Schema**

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| email          | string    | not null, indexed, unique |
| hashedPassword | string    | not null, unique          |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

* index on `email, unique: true`

## `Events`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| genreId       | integer   | not null, foreign key |
| dateId        | integer   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `Users` table
* an event has one user/creator
* `genreId` references `Genre` table
* an event has one genre

## `Genre`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| eventnId      | integer   | not null, foreign key |

* `eventId` references `Events` table
* a genre has many events

## `Attending`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| eventId       | integer   | not null, foreign key |

* `userId` references `Users` table
* `eventId` references `Events` table


