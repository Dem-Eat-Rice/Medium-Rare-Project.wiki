Schema for PostgresQL using Sequelize ORM.

Users table: 
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string    | not null, unique      |
| first name      | string    | not null              |
| last name       | string    | not null              |
| email           | string    | not null, unique      |
| hashed password | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

Posts table: 
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| author ID   | integer   | not null, foreign key to users table |
| title       | string    | not null                             |
| body        | text box  | not null                             |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |

Likes table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| userid      | integer   | not null, foreign key to users table |
| post id     | integer   | not null, foreign key to posts table |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |

Keywords table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| keyword     | string    | not null, unique                     |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |

Keywords-Posts table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| keywordId     | string    | not null, unique                     |
| postId     | string    | not null, unique                     |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |