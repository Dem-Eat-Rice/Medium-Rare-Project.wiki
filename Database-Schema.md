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
* By User (foreign key to users ID)
* title of post (text string)
* body of post/article (text box with formatting)
* likes (number tally of likes for the article)

