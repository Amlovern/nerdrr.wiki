# Database Schema

## database.io code
Table users {
  id int [pk, increment] // auto-increment
  username varchar
  email varchar
  password varchar
}

Table gigs {
  id int [pk, increment]
  ownerId int 
  categoryId int
  queue int
  description text
  price int
  deliveryTimeline int
  returnTimeline int
 }
 
Table categories {
   id int [pk, increment]
   name varchar
 }
 
Table orders {
   id int [pk, increment]
   userId int
   gigId int
   placed datetime
   due datetime
 }

// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one
Ref: users.id > gigs.ownerId

Ref: "gigs"."categoryId" < "categories"."id"

Ref: "orders"."userId" < "users"."id"
Ref: "orders"."gigId" < "gigs"."id"