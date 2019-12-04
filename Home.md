# Introduction

Daison is a database library where instead of the usual SQL language, we use the Haskell language itself. There is no hidden translation to SQL, all the queries are compiled and executed directly in Haskell. The backend for the library is [SQLite](https://www.sqlite.org/index.html) but we have removed the SQL interpreter and replaced it with a native Haskell DSL. 

One advantage of this is that we can store native Haskell data types in the database without conversion to table columns and vice versa.

# Defining a Daison Table

Before you define a table in Daison you first need to declare the necessary Haskell data types, for example:
```haskell
data Student
  = Student 
     { name   :: String
     , code   :: Int
     , grades :: [Int]
     }
```
after that you define the table itself as a Haskell function:
```haskell
students :: Table Student
students = table "students"
```

If the only thing that you need to store for a student is his/her name, code and grades then a plain tuple would work just as well:
```haskell
students :: Table (String,Int,[Int])
students = table "students"
```
However, in the long run using custom data types is more convenient than using tuples.

The whole point of a database is that we should be able to quickly find the information that we need. For that purpose we create search indices over the tables. In Daison a record can be indexed over the result of an arbitrary function applied to that record. The index itself is defined as yet another Haskell function:
```haskell
students_name :: Index Student String
students_name = index students "name" name
```
The example above defines an index by name over the table of students. Note, however, that `name` is nothing else but a record selector, i.e. a function from `Student` to `String`. In principle we could use any function, for instance indexing over the average grade would look like this:
```haskell
avg_grade :: Student -> Double
avg_grade s = fromIntegral (sum (grades s)) / fromIntegral (length (grades s))

students_avg_grade :: Index Student String
students_avg_grade = index students "avg_grade" avg_grade
```

The above definitions defined the indices, but they would not be populated unless if you explicitly ask for that in the table definition:
```haskell
students :: Table Student
students = table "students"
           `withIndex` students_name
           `withIndex` students_avg_grade
```
