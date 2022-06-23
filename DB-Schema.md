# Database Schema

![Screen Shot 2022-06-21 at 20 11 09](https://user-images.githubusercontent.com/87998262/174916673-48bed134-16f2-4477-b20e-586a00557489.png)


##  `Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| hashed_password | string | not null, BINARY |
| email | string | not null, unique |
| profile_pic_url | string | allow null |


##  `Servers`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| banner_url | string | allow null |
| server_icon_url | string | allow null |
| owner_id | integer | not null, foreign key |
| dm_channel | boolean | default: False |
| public | boolean | default: True |

* owner_id references Users table

##  `Server_Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| server_id | integer | not null, foreign key |

* user_id references Users table
* server_id references Servers table


##  `Channels`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| server_id | integer | not null, foreign key |

* server_id references Servers table


##  `Channel_Messages`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| content | text | not null |
| channel_id | integer | not null, foreign key |

* user_id references Users table
* channel_id references Channels table

##  `Friends`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| status | boolean | default: False |
| user_id | integer | not null, foreign key |
| friend_id | integer | not null, foreign key |

* user_id references Users table
* friend_id references Users table