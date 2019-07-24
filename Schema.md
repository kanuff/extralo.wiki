# Database Schema
***
## Users
| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| id              |  integer  | not null, primary key     |
| username        |   string  | not null, indexed, unique |
| email           |   string  | not null                  |
| password_digest |   string  | not null                  |
| session_token   |   string  | not null, indexed, unique |
| created_at      |  datetime | not null                  |
| updated_at      | datetime  | not null                  |

## Boards
| column name | data type | details                 |
|-------------|:---------:|-------------------------|
| id          |  integer  | not null, primary key   |
| creator_id  |  integer  | not null, foreign key   |
| title       |   string  | not null                |
| description |   string  | allow null              |
| starred     |  boolean  | not null, default false |

## Lists
| column name | data type | details                 |
|-------------|:-----------:|-------------------------|
| id          | integer   | not null, primary key   |
| board_id    | integer   | not null, foreign key   |
| archived    | boolean   | not null, default false |
| title       | string    | not null                |
| ord         | integer   | not null                |

## Cards
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| list_id     | integer   | not null, foreign_key   |
| archived    | boolean   | not null, default false |
| title       | string    | not null                |
| description | string    | allow null              |
| ord         | integer   | not null                |

## Comments
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| card_id     | integer   | not null, foreign_key   |
| author_id       | integer    | not null, foreign_key                |
| body | string    | allow null              |
| ord         | integer   | not null                |

## Board-Admins
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| board_id    | integer   | foreign key |

## Board-Members
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| board_id    | integer   | foreign key |

## Board-Watchers
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| board_id    | integer   | foreign key |

## Board-Lists
| column name | data type | details |
|-------------|-----------|---------|
| list_id     | integer   | foreign key |
| board_id    | integer   | foreign key |

## List-Cards
| column name | data type | details |
|-------------|-----------|---------|
| list_id     | integer   | foreign key |
| card_id    | integer   | foreign key |

## Card-Members
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| card_id    | integer   | foreign key |



