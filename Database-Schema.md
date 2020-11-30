Schema for PostgresQL using Sequelize ORM.

Users table: 
* ID (primary key)
* First Name (text string)
* Last Name (text string)
* Email (text string)
* Pass hash 

Posts table: 
* By User (foreign key to users ID)
* title of post (text string)
* body of post/article (text box with formatting)
* likes (number tally of likes for the article)

