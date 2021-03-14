## User Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | varchar   | not null, unique      |
| email       | varchar   | not null, unique      |
| password    | varchar   | not null              |

***

## Profile Picture Table
| Column Name | Data Type | Details                    |
|-------------|-----------|----------------------------|
| id          | integer   | not null, primary key      |
| userID      | integer   | foreign key to users table |
| picURL      | varchar   |                            |

***

## Profile Table
| Column Name | Data Type | Details                    |
|-------------|-----------|----------------------------|
| id          | integer   | not null, primary key      |
| userID      | integer   | foreign key to users table |
| aboutMe     | varchar   |                            |
| location    | varchar   |                            |
| nin_gt      | varchar   |                            |
| ps_gt       | varchar   |                            |
| xbox_gt     | varchar   |                            |
| steam_gt    | varchar   |                            |
| discord_gt  | varchar   |                            |

***

## Games Table
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| gamename     | varchar   | not null              |
| publisher    | varchar   | not null              |
| release year | date      | not null              |
| about        | varchar   |                       |

***

## Game Posters Table
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| id          | integer   | not null, primary key                |
| PosterURL   | varchar   |                                      |
| gameId      | integer   | not null, foreign key to games table |

***

## Walkthroughs Table
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| id          | integer   | not null, primary key                |
| title       | varchar   | not null                             |
| walkimage   | varchar   |                                      |
| walkbody    | varchar   | not null                             |
| userId      | integer   | not null, foreign key to users table |
| gameId      | integer   | not null, foreign key to games table |

***

## Walkthrough Comments Table
| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| comment     | varchar   | not null                          |
| walkId      | integer   | foreign key to walkthroughs table |
| userId      | integer   | foreign key to users table        |




![DB Schema](https://github.com/ggard214/Gwimer/blob/master/schema.png)