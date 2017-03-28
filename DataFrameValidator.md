A trait to validate the presence or absence of columns in a DataFrame.

Custom transformations often make assumptions about the presence or absence of columns in the DataFrame.  It's important to document these dependencies in the code and provide users with descriptive error messages if assumptions are not met.

Here's an example of a custom transformation that uses the `validatePresenceOfColumns` validation.

```scala
import com.github.mrpowers.spark.daria.sql.DataFrameValidator

object MyTransformations extends DataFrameValidator {

  def withStandardizedPersonInfo(df: DataFrame): DataFrame = {
    val requiredColNames = Seq("name", "age")
    validatePresenceOfColumns(df, requiredColNames)
    // some transformation code
  }

}
```

## validatePresenceOfColumns()

Validates if columns are included in a DataFrame.

## validateSchema()

Validates the schema of a DataFrame.

## validateAbsenceOfColumns()

Validates columns are not included in a DataFrame.