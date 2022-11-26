# Database Sentences

- [Given](#given)
    - [Liquibase script initialization](#liquibase-script-initialization)
    - [SQL statement execution](#sql-statement-execution)
- [Then](#then)
    - [Database data comparison](#database-data-comparison)


## Given
### Liquibase script initialization
```gherkin
Scenario:
  Given that the database was initialized with the liquibase file {string}
```

Executes a liquibase script to prepare the database.

See examples under [src/test/resources/features/database/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/database/).

### SQL statement execution
```gherkin
Scenario:
    Given that the SQL statements from the SQL file {string} was executed
```

Executes an SQL script to prepare/change the database.

See examples under [src/test/resources/features/database/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/database/).

## Then
### Database data comparison
```gherkin
Scenario:
  Then I ensure that the result of the query of the file {string} is equal to the CSV file {string}
```

Executes an SQL query from a file and compares the result in CSV format with the contents of the second file.
The conversion of the database result to CSV is done internally.

See examples under [src/test/resources/features/database/](https://github.com/Ragin-LundF/bbd-cucumber-gherkin-lib/tree/main/src/test/resources/features/database/).
