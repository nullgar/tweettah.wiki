![DB Schema V2](https://user-images.githubusercontent.com/61948122/187349988-80547c7a-b56c-4a62-b18a-1192c41589d4.png)




## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
profile_pic | string(350) | nullable
email | email | not null, unique
hashedPassword | string.binary | not null
createdAt | datetime | not null
updatedAt | datetime | not null


## Users Relationships 
* A User has many Tweets
* A User has many Comments
* A User can have many Images
* A user can follow many users

## Tweets
column name | data type | details
-- | -- | --
id | int | not null, primary key
user_id | int | not null
tweet | varchar(150) | not null
images_id | int | nullable
created_at | timestamp | not null
updated_at | timestamp | not null

## Comment Relationships
* A tweet belongs to one user
* A tweet can have many images

## Comments
column name | data type | details
-- | -- | --
id | int | not null, primary key
user_id | int | not null
tweet_id | int | not null
comment | varchar(150) | not null
created_at | timestamp | not null
updated_at | timestamp | not null


* user_id references users.id 
* tweet_id references tweet.id
* images_id references image.id

## Comment Relationships
* A comment belongs to one user
* A comment belongs to one tweet

## Images 
column name | data type | details
-- | -- | --
id |int | not null, primary key
tweet_id | int | not null
url | varchar(350) | not null
created_at | timestamp | not null
updated_at | timestamp | not null

* tweet_id references tweet.id

## Images Relationships 
* Images belong to one one tweet

# Following
column name | data type | details
-- | -- | --
id | int | not null, primary key
user_id |int| not null
following_id | int | not null

* userId references users.id
* following_id references a user to follow

## Following Table
* The following table will have a one to one relationship in each column
but will allow for many to many relationships 


![DB Schema v1](https://user-images.githubusercontent.com/61948122/187281204-bcdbc33c-c4aa-4dd9-a7bc-c35b54709310.png)
