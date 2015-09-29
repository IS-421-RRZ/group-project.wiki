
Users Table:

- User_ID (Primary key)

- First Name

- Last Name

- Username

- Password

- E-mail

**Users Table SQL:**

CREATE table _Users_(

User_ID 
intenger         primary key,

First Name
char(25) not null,

Last Name
char(25) not null,

Username 
varchar(25) not null,

Password 
varchar(20) not null,

E-mail
varchar(50) not null unique,

);

| User_ID       | First Name    |    Last Name   |   Username    | Password    | E-mail      |
| ------------- | ------------- |  ------------- | ------------- |-------------|-------------|
| Content Cell  | Content Cell  |  Content Cell  | Content Cell  |Content Cell |Content Cell |

**Insert users SQL:**


INSERT INTO Users (First Name, Last Name, Username, Password, E-mail)

VALUES ('Test','Test','Test1','password1','Test1@aol.com'); 


| User_ID       | First Name    |    Last Name   |   Username    | Password    | E-mail      |
| ------------- | ------------- |  ------------- | ------------- |-------------|-------------|
| 1             | Test          |  Test          | Test1         |password1    |Test1@aol.com  |



