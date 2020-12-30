A list of ongoing feature developments and their respective MVP's.

NiceBytes is a clone of GoodReads where:
* Restaurants are akin to books;
* Restaurants are visited and reviewed where books are read and reviewed; and
* Restaurants can be added to collections where books are added to bookshelves.

Each of the original requirements are translated to the NiceBytes equivalents below:

## 1. Hosting on Heroku (MVP0)

## 2. New Account Creation (MVP0)
**In Schema:** `Users` relation in Postgres.

## 3. Spots (Books Equivalent, MVP1)
**In Schema:** `Spots` relation in Postgres.

## 4. Spot Collections (Bookshelves Equivalent, MVP2)
**In Schema:** `UserSpots` relation in Postgres, a join table of `Users` and `Spots`.

## 5. Visited Status (Read Status Equivalent, MVP3)
**In Schema:** `UserSpots` relation in Postgres, a join table of `Users` and `Spots`.

## 6. Reviews (MVP4)
**In Schema:** `UserSpots` relation in Postgres, a join table of `Users` and `Spots`.