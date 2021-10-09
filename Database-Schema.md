![](https://i.imgur.com/BZArnys.png)

```js
Table users {
  id int [pk, increment]
  userName varchar [not null]
  email varchar [not null]
  hashedPassword varchar [not null]
  created_at timestamp
  updatedAt timestamp
}


Table comments {
  id int [pk, increment, not null]
  userId int [ref: > users.id]
  imageId int [ref: > images.id]
  comment text [not null]
  created_at timestamp
  updatedAt timestamp
}

Table images {
  id int [pk, increment]
  userId int [ref: > users.id]
  albumId int [ref: > albums.id]
  imageUrl varchar
  content text
  created_at timestamp
  updatedAt timestamp
}

Table albums {
  id int [pk, increment]
  userId int [ref: > users.id]
  title varchar
  created_at timestamp
  updatedAt timestamp
}
```