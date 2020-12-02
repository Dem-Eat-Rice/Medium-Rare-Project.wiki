Schema for PostgresQL using Sequelize ORM.

Users table: 
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string(15)| not null, unique      |
| first name      | string(30)| not null              |
| last name       | string(30)| not null              |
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
| body        | text      | not null                             |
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

Tags table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| tag         | string    | not null, unique                     |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |

Comments table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| comment     | text      | not null,                            |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |

TagPosts table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| tagId       | integer   | not null, foreign key to tags table  |
| postId      | integer   | not null, foreign key to posts table |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |

CommentPosts table:
| Column Name | Data Type | Details                              |
|-------------|-----------|--------------------------------------|
| ID (pk)     | integer   | not null, primary key                |
| commentId   | integer   | not null, foreign key to tags table  |
| postId      | integer   | not null, foreign key to posts table |
| userId      | integer   | not null, foreign key to users table |
| created at  | datetime  | not null                             |
| updated at  | datetime  | not null                             |