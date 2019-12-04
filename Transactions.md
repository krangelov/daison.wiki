In order to anything with a Daison database, you first need to start a transaction. The SQLite backend supports multiple readers/single writer access. Correspondingly there are read-only and read-write transactions. This is reflected with the `AccessMode` data type:
```haskell
data AccessMode = ReadWriteMode | ReadOnlyMode
```

The transaction itself is started by using:
```haskell
runDaison :: Database -> AccessMode -> Daison a -> IO a
```
This function takes a database and an access mode and performs an operation in the `Daison` monad. The operation can create/drop tables, query the data or modify the data. If the operation is performed without any exceptions, then the transaction will be automatically committed. In case of exceptions the transaction will be rolled back.