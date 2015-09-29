![](https://web.njit.edu/~rv253/DataModel.png)


Users Table:

- User_ID (Primary key)

- Username

- Password

- E-mail

**Users Table SQL:**

CREATE table _Users_(

User_ID 
intenger         primary key,

Username 
varchar(25) not null,

Password 
varchar(20) not null,

E-mail
varchar(50) not null unique,

);

| User_ID       | Username      |    Password    |   E-mail      |
| ------------- | ------------- |  ------------- | ------------- |
| Content Cell  | Content Cell  |  Content Cell  | Content Cell  |

**Insert users SQL:**


INSERT INTO Users (Username, Password, E-mail)

VALUES ('Test1','password1','Test1@aol.com'); 

| User_ID       | Username      |    Password    |   E-mail      |
| ------------- | ------------- |  ------------- | ------------- |
| 1             | Test1         |  password1     | Test1@aol.com |


