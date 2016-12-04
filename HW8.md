For this homework you should use the Chinook sample database. For each problem, test you queries at the command line. Once the query works, put it in a file called prob1.sql, etc. You can run the query (or queries) in a file by doing, for example,
```bash
prob1.sql | sqlite3 test.db
```
WARMUP: The problems below are designed test your understanding of SQL and some are fairly challenging. Before attempting them, try writing some queries of increasing complexity. Read through the intro chapters of one of the books I recommended in the lecture and make sure you understand SELECT and in particular JOIN, ON, WHERE, LIMIT, ORDER, GROUP BY, COUNT, and other modifications you can make to select's behavior. Make up an interesting query that tests your understanding of each keyword. 

1. Write a query that lists the names and durations in minutes:seconds all tracks on the album "Temple of the Dog". For this you will need to write an inner join with an "ON" expression that ensures that album id is the same for each row, and a "WHERE" expression that finds the desired album. 

1. Write a query that finds the longest track in the database and prints out the name of the track, the name of the album it is on, and the name of the artist who made the track. Here you'll need "ORDER BY" and "LIMIT".

1. The Invoice and InvoiceLine tables contain information about what tracks each customer has purchased. Write a query that prints out the names or and total amounts spent by the ten highest spending customers. 

1. Write a query finds the ten most popular (most purchased) tracks.

1. Write a SQL query to list the titles of all albums with tracks longer than 6 minutes on them. Note that the length of a track is in milliseconds in the database.

1. Write a query that lists the name of each album, the number of songs on the album, and the total duration of the album.

1. Write a query that lists the name of each artist and the duration in minutes of all tracks made by the artist (assuming the artist wrote all tracks on an album for which they are the artist). List only the top ten most productive artists.

1. Write a query that lists the name of each artist and the amount of money that has been spent on tracks made by that artist. List only the top ten highest grossing artists.