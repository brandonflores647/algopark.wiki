# Database Schema
<div align="center">

![AlgoPark](https://user-images.githubusercontent.com/100805072/182246370-08de4d89-ab9f-4444-a6e4-b1cc5c67de63.png)

</div>

## Users
| Column Name    |  Data Type  |     Details    |
|----------------|:-----------:|---------------:|
| id             |   integer   | (PK), not null |
| username       |  string(20) |       not null |
| email          | string(100) |       not null |
| hashedPassword | string(100) |       not null |
| createdAt      |  timestamp  |       not null |
| updatedAt      |  timestamp  |       not null |

## Maps
| Column Name |  Data Type |     Details    |
|-------------|:----------:|---------------:|
| id          |   integer  | (PK), not null |
| name        | string(20) |       not null |
| ownerId     |   integer  | (FK), not null |
| createdAt   |  timestamp |       not null |
| updatedAt   |  timestamp |       not null |

## Object
| Column Name | Data Type |     Details    |
|-------------|:---------:|---------------:|
| id          |  integer  | (PK), not null |
| typeId      |  integer  | (FK), not null |
| mapId       |  integer  | (FK), not null |
| xPos        |  integer  |       not null |
| yPos        |  integer  |       not null |

## ObjectType
| Column Name     | Data Type |     Details    |
|-----------------|:---------:|---------------:|
| id              |  integer  | (PK), not null |
| name            |   string  |       not null |
| canCross        |  boolean  |       not null |
| speedMultiplier |  decimal  |       not null |
| isStart         |  boolean  |       not null |
| isEnd           |  boolean  |       not null |