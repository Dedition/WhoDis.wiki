# Database Schema

![Screen Shot 2022-06-21 at 20 11 09](https://user-images.githubusercontent.com/87998262/174916673-48bed134-16f2-4477-b20e-586a00557489.png)


##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| hashed_password | string | not null, BINARY |
| email | string | not null, unique |
| profile_pic_url | string | allow null |


## `servers`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| banner_url | string | not null |
| server_icon_url | string | allow null |
| owner_id | integer | not null, foreign key |
| dm_channel | boolean | default: False |
| public | boolean | default: False |


## `server_users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| server_id | integer | not null, foreign key |


## `channels`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| server_id | integer | not null, foreign key |


## `channel_messages`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| content | text | not null |
| channel_id | integer | not null, foreign key |


## `friends`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| status | boolean | default: False |
| user_id | integer | not null, foreign key |
| friend_id | integer | not null, foreign key |