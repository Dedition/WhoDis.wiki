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