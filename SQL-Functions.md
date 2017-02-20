# SQL Functions

[Spark provides a variety of SQL functions](http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.sql.functions$) and this library augments the built-in functions.

## Typical Functions

The `count` method returns the number of elements in a group and has the following method signature.

```scala
def count(e: Column): Column
```

The functions take an `org.apache.spark.sql.Column` object as an argument and return a `org.apache.spark.sql.Column` object.

Methods added to the `com.github.mrpowers.spark.daria.sql.functions` object should have a similar method signature.

## `yeardiff`

The `yeardiff` function returns the number of years between two datetime columns.

Suppose we have the following `testDf`

```
+--------------------+--------------------+
|      first_datetime|     second_datetime|
+--------------------+--------------------+
|2016-09-10 00:00:...|2001-08-10 00:00:...|
|2016-04-18 00:00:...|2010-05-18 00:00:...|
|2016-01-10 00:00:...|2013-08-10 00:00:...|
|                null|                null|
+--------------------+--------------------+
```

We can run the `yeardiff` function as follows:

```scala
import com.github.mrpowers.spark.daria.sql.functions._

val actualDf = testDf
  .withColumn("num_years", yeardiff(col("first_datetime"), col("second_datetime")))

actualDf.show()
```

Console output:

```
+--------------------+--------------------+------------------+
|      first_datetime|     second_datetime|         num_years|
+--------------------+--------------------+------------------+
|2016-09-10 00:00:...|2001-08-10 00:00:...|15.095890410958905|
|2016-04-18 00:00:...|2010-05-18 00:00:...| 5.923287671232877|
|2016-01-10 00:00:...|2013-08-10 00:00:...| 2.419178082191781|
|                null|                null|              null|
+--------------------+--------------------+------------------+
```