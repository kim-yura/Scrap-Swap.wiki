![](https://user-images.githubusercontent.com/89601983/153723008-7c00c405-845f-4df9-9fe2-7fef0f0c5d1a.png)

### `users`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| username        | varchar      | not null, unique         |
| hashedPassword  | varchar      | not null                 |
| email           | varchar      | not null, unique         |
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
| imagePath       | varchar      |                          |
| yarnWeightId    | int          | not null, foreign key    |
| fiberContent    | varchar      |                          |
| yardage         | int          | not null                 |
| allergens       | varchar      |                          |
| createdAt       | timestamp    | not null                 |

* `userId` references `users` table
* `yarnWeightId` references `yarnWeights` table

### `comments`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| id              | int          | not null, pk, increment  |
| scrapId         | int          | not null, foreign key    |
| userId          | int          | not null, foreign key    |
| content         | varchar      | not null                 |
| createdAt       | timestamp    | not null                 |

* `scrapId` references `scraps` table
* `userId` references `users` table

### `likes`
| column name     | data type    | details                  |
| ---             | ---          | ---                      |
| userId          | int          | not null, foreign key    |
| scrapId         | int          | foreign key              |
| commentId       | int          | foreign key              |
| createdAt       | timestamp    | not null                 |

* `userId` references `users` table
* `scrapId` references `scraps` table
* `commentId` references `comments` table