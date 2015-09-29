![](https://web.njit.edu/~rv253/DataModel.png)


| User_ID       | Username      |    User_ID     |   E-mail      |
| ------------- | ------------- |  ------------- | ------------- |
| Content Cell  | Content Cell  |  Content Cell  | Content Cell  |


Users Table:

- User_ID (Primary key)

- Username

- Password

- E-mail

Users Table SQL CODE:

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

