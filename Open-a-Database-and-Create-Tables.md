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
          runDaison db ReadWriteMode $ do
            createTable students
          closeDB db
```

Using `createTable` creates the table in the database, but fails if a table with that name already exists. If you want to create a table only if it is not created yet then use `tryCreateTable` instead. Creating a table automatically creates all associated indices as well.

Function `runDaison` starts the transaction in which the table creation should happen. The first argument is the database and second is either `ReadOnlyMode` or `ReadWriteMode`. The SQLite backend allows multiple readers but only a single writer. This means that `ReadWriteMode` should be used only if the transaction involves changes in the database; for all other cases use `ReadOnlyMode` to allow for concurrent access.

After a table is created you can rename it:
```haskell
runDaison db ReadWriteMode $ do
  bar <- renameTable foo "bar"
  ...
```
Once this is done, using the old table name `foo` will result in an error. In order to access the data you should use `bar` instead.

Changing the type of the table is possible with `alterTable`:
```haskell
runDaison db ReadWriteMode $ do
  alterTable foo bar modify
where
  modify = ...
```
Here you need the definitions of two tables `foo :: Table a` and `bar :: Table b`, and a function `modify :: a -> b`.

Finally if you want to remove a table just use `dropTable` or `tryDropTable`.