# Database Schema

![Coffee Roasting](https://user-images.githubusercontent.com/39279427/109909100-1fb17300-7c6b-11eb-880d-4cd6400ca1fb.png)



## [](#users)`users`

| column name      | data type  | details                   |
| ---------------- | ---------  | ------------------------- |
| `id`             | integer    | not null, primary key     |
| `username`       | string(30) | not null, unique          |
| `email`          | string(50) | not null, unique          |
| `hashedPassword` | binary     | not null                  |
| `profileImageUrl`| string     | null                      |
| `bio`            | text       | null                      |
| `streetAddress`  | string     | null                      |
| `city`           | string     | null                      |
| `zipcode`        | string(5)  | null                      |
| `created_at`     | timestamp  | not null                  |
| `updated_at`     | timestamp  | not null                  |


## [](#images)`images`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `userId`      | integer   | not null, foreign key          |
| `typeId`      | integer   | not null                       |
| `type`        | enum      | not null                       |
| `imageUrl`    | string    | not null                       |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |


## [](#orders)`orders`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `orderStatus` | string    | not null,                      |
| `purchaserId` | integer   | not null                       |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |


## [](#roaster)`roaster`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `userId`      | integer   | not null, foreign key          |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |


## [](#reviews)`reviews`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `productId`   | integer   | not null, foreign key          |
| `userId`      | integer   | not null, foreign key          |
| `content`     | text      | not null                       |
| `roastRating` | integer   | not null                       |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |


## [](#products)`products`

| column name      | data type | details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `name`           | string(30)| not null                       |
| `orderId`        | integer   |                                |
| `roastId`        | integer   | not null                       |
| `price`          | integer   | not null, foreign key          |
| `description`    | text      |                                |
| `sweetness`      | integer   |                                |
| `acidity`        | integer   | not null                       |
| `mouthfeel`      | string    | not null, foreign key          |
| `flavour`        | array[str]|                                |
| `created_at`     | timestamp | not null                       |
| `updated_at`     | timestamp | not null                       |


## [](#locations)`locations`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `roastId`     | integer   | not null                       |
| `name`        | string    | not null                       |
| `lng`         | float     | not null                       |
| `lat`         | float     | not null                       |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |


## [](#likes)`likes`

| column name      | data type | details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `likedId`        | integer   | not null                       |
| `likeableType`   | enum      | not null                       |
| `created_at`     | timestamp | not null                       |
| `updated_at`     | timestamp | not null                       |