Open and closing a database is simply:
```haskell
main = do db <- openDB "student_database.db"
          closeDB db
```
If a file with that name does not exist then a new database with that name will be created. The new database will not have any tables by default. You have to ask for the creation of each table separately. For example:
```haskell
data Student
  = Student 
     { name   :: String
     , code   :: Int
     , grades :: [Int]
     }

avg_grade :: Student -> Double
avg_grade s = fromIntegral (sum (grades s)) / fromIntegral (length (grades s))

students :: Table Student
students = table "students"
           `withIndex` students_name
           `withIndex` students_avg_grade

students_name :: Index Student String
students_name = index students "name" name

students_avg_grade :: Index Student String
students_avg_grade = index students "avg_grade" avg_grade

main = do db <- openDB "student_database.db"
          createTable students
          closeDB db
```

Using `createTable` creates the table in the database, but fails if a table with that name is already created. If you want to create a table only if it is not created yet then use `tryCreateTable` instead. Creating a table automatically creates all associated indices as well.