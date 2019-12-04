# Introduction

Daison is a database library where instead of the usual SQL language, we use the Haskell language itself. There is no hidden translation to SQL, all the queries are compiled and executed directly in Haskell. The backend for the library is [SQLite](https://www.sqlite.org/index.html) but we have removed the SQL interpreter and replaced it with a native Haskell DSL. 

One advantage of this is that we can store native Haskell data types in the database without conversion to table columns and vice versa.

# Defining a Daison Table

Before you define a table in Daison you first need to declare the necessary Haskell data types, for example:
```haskell
data Person
  = Person 
     { name :: String
     , age  :: Int
     }
```
after that you define the data itself as a Haskell function:
```haskell
people = table Person`
```

If the only thing that you need to store for a person is his name and age then a plain tuple would work just as well:
```haskell
people = table (String,Int)
```
However, in the long run using custom data types is more convenient than using tuples.

