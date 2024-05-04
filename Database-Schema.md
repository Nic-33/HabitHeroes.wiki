# Database Schema

## users

| column name | data type | details |
|-|-|-|
| id |  int | not null, primary key     |
| username | string| |
| email | string| |
| hashed_password | string| |
| first_name | string| |
| last_name | string| |
| last_login | date| |
| avatar_url | string| |
| about | string| |

## todos

| column name | data type | details |
|-|-|-|
| id | int | not null, primary key     |
| user_id | int | foreign key to users.id, not null |
| title | string | not null |
| description | string | not null |
| difficulty | int | not null |
| due_date | date | not null |
| completed | bool | |

## habits

| column name | data type | details |
|-|-|-|
| id | int | not null, primary key     |
| user_id | int | foreign key to users.id |
| title | string | not null |
| description | string | not null |
| difficulty | int | not null |
| frequency | enum | |
| date_to_reset | date | |
| pos | bool | |
| neg | bool | |
| pos_count | int | |
| neg_count | int | |

## dailies

| column name | data type | details |
|-|-|-|
| id | int | not null, primary key     |
| user_id | int | foreign key to users.id, not null |
| title | string | not null |
| description | string | not null |
| difficulty | int | not null |
| repeats_frequency | enum | |
| repeats_frame | enum | |
| repeats_on | enum | |
| date_to_reset | date | |
| streak | enum | |
| due_date | date | |
| completed | bool | |
