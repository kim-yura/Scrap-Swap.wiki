![Database Schema](https://user-images.githubusercontent.com/89601983/155236765-7fc14493-2eab-4d3b-b973-438700e7a62a.png)

### `users`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| username        | varchar      | not null, unique         |
| hashedPassword  | varchar      | not null                 |
| email           | varchar      | not null, unique         |
| profilePicUrl   | varchar      |                          |
| bio             | varchar      |                          |
| createdAt       | timestamp    | not null                 |


### `follows`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| followerId      | int          | not null, foreign key    |
| followingId     | int          | not null, foreign key    |

* `followerId` references `users` table
* `followingId` references `users` table

### `yarnWeights`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| name            | varchar      | not null                 |

### `scraps`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| userId          | int          | not null, foreign key    |
| title           | varchar      | not null                 |
| imageUrl        | varchar      |                          |
| yarnWeightId    | int          | not null, foreign key    |
| fiberContent    | varchar      |                          |
| yardage         | int          | not null                 |
| allergens       | varchar      |                          |
| swapTargetId    | int          | not null                 |
| colors          | varchar      | not null                 |
| createdAt       | timestamp    | not null                 |

* `userId` references `users` table
* `yarnWeightId` references `yarnWeights` table
* `swapTargetId` references `swapTargets` table

### `swapTargets`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| name            | varchar      | not null                 |

### `comments`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| scrapId         | int          | not null, foreign key    |
| userId          | int          | not null, foreign key    |
| reply           | int          |                          |
| content         | varchar      | not null                 |
| createdAt       | timestamp    | not null                 |

* `scrapId` references `scraps` table
* `userId` references `users` table

### `likes`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| userId          | int          | not null, foreign key    |
| scrapId         | int          | foreign key              |
| createdAt       | timestamp    | not null                 |

* `userId` references `users` table
* `scrapId` references `scraps` table