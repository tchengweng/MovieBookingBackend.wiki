# MongoDB Atlas Database

The backend database is running on MongoDB Atlas free tier.

## Data management
Database entries can be managed using the MongoDB web app or [Mongo Database Tools].

Mongo CLI example ([mongoexport], [mongoimport])
```sh
mongoexport --uri mongodb+srv://username:password@cluster0.farnn.mongodb.net/MovieAppDatabase --collection Movie --type json --out movie.json

mongoimport --uri mongodb+srv://username:password@cluster0.farnn.mongodb.net/MovieAppDatabase --drop --mode upsert --collection Movie --type json --file movie.json
```


[Mongo Database Tools]:<https://docs.mongodb.com/database-tools/>
[mongoimport]: <https://docs.mongodb.com/database-tools/mongoimport/>
[mongoexport]: <https://docs.mongodb.com/database-tools/mongoexport/>

