Schema for PostgresQL using Sequelize ORM.

Users table: 
* ID (primary key), integer, not null
* Username (text string), not null, unique
* First Name (text string), not null
* Last Name (text string), not null
* Email (text string), not null, unique
* Pass hash, not null 

Posts table: 
* By User (foreign key to users ID)
* title of post (text string)
* body of post/article (text box with formatting)
* likes (number tally of likes for the article)

