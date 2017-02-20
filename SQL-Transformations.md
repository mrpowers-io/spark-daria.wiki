# SQL Transformations

SQL transformations take a DataFrame as an argument and return a DataFrame. They are suitable arguments for the `Dataset#transform` method.

## toSnakeCase()

The `toSnakeCase` method converts all the column names to snake\_case.

```scala
import com.github.mrpowers.spark.daria.sql.transformations._

val sourceDf = Seq(
  ("funny", "joke")
).toDF("A b C", "de F")

val actualDf = sourceDf.transform(snakeCaseColumns)

actualDf.show()
```

Console output:

```
+-----+----+
|a_b_c|de_f|
+-----+----+
|funny|joke|
+-----+----+
```