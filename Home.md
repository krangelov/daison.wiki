Daison is a database library where instead of the usual SQL language, we use the Haskell language itself. There is no hidden translation to SQL, all the queries are compiled and executed directly in Haskell. The backend for the library is [SQLite](https://www.sqlite.org/index.html) but we have removed the SQL interpreter and replaced it with a native Haskell DSL. 

One advantage of this is that we can store native Haskell data types in the database without conversion to table columns and vice versa.

For a tutorial about using Dison follow the pages in the sidebar.