# Database Schema
***
## Users
| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| id              |  integer  | not null, primary key     |
| email           |   string  | not null, indexed, unique                  |
| name            |   string  | not null                  |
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

* `creator_id` references `User table`

## Lists
| column name | data type | details                 |
|-------------|:-----------:|-------------------------|
| id          | integer   | not null, primary key   |
| board_id    | integer   | not null, foreign key   |
| next_list_id     | integer   | not null, foreign key           |
| prev_list_id     | integer   | not null, foreign key   |
| archived    | boolean   | not null, default false |
| title       | string    | not null                |


* `board_id` references `Board table`
* `next_list_id` and `prev_list_id` self-reference the `List` table to create linked-lists of `List` objects

## Cards
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| list_id     | integer   | not null, foreign_key   |
| next_card_id     | integer   | not null, foreign key                |
| prev_card_id     | integer   | not null, foreign key                |
| archived    | boolean   | not null, default false |
| title       | string    | not null                |
| description | string    | allow null              |



* `list_id` references `List table`
* `next_card_id` and `prev_card_id` self-reference the `Card` table to create linked-lists of `Card` objects

## Comments
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| card_id     | integer   | not null, foreign_key   |
| author_id       | integer    | not null, foreign_key                |
| next_comment_id     | integer   | not null, foreign key                |
| prev_comment_id     | integer   | not null, foreign key                |
| body | string    | not null              |

* `card_id` references `Card table`
* `author_id` references `User table`
* `next_comment_id` and `prev_comment_id` self-reference the `Comment` table to create linked-lists of `Comment` objects

## Labels
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| color       | string    | not null                |
| name        | string    | allow null              |

## Actions
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| description | string    | not null, unique        |
| receiver_type | string| not null |

* `receiver_type` is a string of either "Card", "List", or "Board" that describe what object received the action
* `description` states what the action performed was i.e. "archived list" or "moved card"


## Due-Dates
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| card_id     | integer   | not null, unique, foreign key|
| date        | datetime  | not null                |
| reminder    | datetime  | allow null              |

* `card_id` references `Card table`

## Checklist Items
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| card_id     | integer   | not null, foreign key   |
| done        | boolean   | not null, default false |
| body        | string    | not null                |

* `card_id` references `Card table`

## Board-Admins
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| board_id    | integer   | foreign key |

* The combination of [`user_id`, `board_id`] is unique - a user cannot be an admin to the same board twice


## Board-Members
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| board_id    | integer   | foreign key |
| can_comment    | boolean   | default false|
| can_edit    | boolean   | default false |

* The combination of [`user_id`, `board_id`] is unique - a user cannot belong to the same board twice

## Board-Watchers
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| board_id    | integer   | foreign key |

* The combination of [`user_id`, `board_id`] is unique - a user cannot watch the same board twice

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

* The combination of [`user_id`, `card_id`] is unique - a user cannot belong to the same card twice


## Card-Watchers
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| card_id    | integer   | foreign key |

* The combination of [`user_id`, `card_id`] is unique - a User cannot watch the same Card twice

## Card-Labels
| column name | data type | details |
|-------------|-----------|---------|
| card_id     | integer   | foreign key |
| label_id    | integer   | foreign key |

* The combination of [`card_id`, `label_id`] is unique - a Card cannot have the same Label twice


## User-Activity
| column name | data type | details |
|-------------|-----------|---------|
| user_id     | integer   | foreign key |
| action_id    | integer   | foreign key |
