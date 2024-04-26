# Database Schema

## users

| column name | data type | details |
|-|-|-|
| id |  int | not null, primary key     |
| username | string
| password | string
| email | string

## stats
| column name | data type | details |
|-|-|-|
  | id | int | not null, primary key     |
 | userid | int |
  | health | int |
  | exp | int |
  | level | int |
  | next_level_exp | int|
  | gold | float |

## habits
| column name | data type | details |
|-|-|-|
 | id | int | not null, primary key     |
 | title | string |
  | notes | string |
  | resetdate | date |
  | count | int |
  | difficulty | int |
  | negative | bool |
  | positive | bool |

## dailies
| column name | data type | details |
|-|-|-|
 | id | int | not null, primary key     |
 | title | string |
  | notes | string |
  | resetdate | date |
  | count | int |
  | difficulty | int |
  | negative | bool |
  | positive | bool |

## todos
| column name | data type | details |
|-|-|-|
 | id | int | not null, primary key     |
 | title | string |
  | notes | string |
  | resetdate | date |
  | count | int |
  | difficulty | int |
  | negative | bool |
  | positive | bool |