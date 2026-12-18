# PHP [MySQL]

## Database

```sql
CREATE DATABASE college;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);
```

## PHP MySQL Connect with Database

In PHP you can easily do this using the ``mysqli_connect()`` function. All communication between PHP and the MySQL database server takes place through this connection. Here're the basic syntaxes for connecting to MySQL using MySQLi and PDO extensions:

Syntax: MySQLi

```php
$conn = mysqli_connect("hostname", "username", "password", "database");
```

```php
mysqli_close($conn);
```

Example:

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "college");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
mysqli_close($conn);
?>
```
## Important functions:

| Function               | Parameters      | Purpose                                           | Return Type               |
| ---------------------- | --------------- | ------------------------------------------------- | ------------------------- |
| `mysqli_query()`       | `$conn`, `$sql` | Executes an SQL query.                            | `mysqli_result` or `bool` |
| `mysqli_fetch_assoc()` | `$result`       | Fetches one row as an associative array.          | `array` or `null`         |
| `mysqli_num_rows()`    | `$result`       | Returns the total number of rows in a result set. | `int`                     |

## Important Error:

| Function                 | Parameters            | Purpose                                             | Return Type                      |
| ------------------------ | --------------------- | --------------------------------------------------- | -------------------------------- |
| `mysqli_error()`         | `$conn`               | Returns the last database error message.            | `string`                         |
| `mysqli_connect_error()` | None                  | Returns the last connection error message.          | `string`                         |
| `die()`                  | `$message` (optional) | Displays a message and terminates script execution. | No return (terminates execution) |

## Inserting

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "college");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
$sql = "INSERT INTO students (name, email, age)
        VALUES ('Ram', 'ram@gmail.com', 20)";

if (mysqli_query($conn, $sql)) {
    echo "Record inserted successfully";
} else {
    echo "Error: " . mysqli_error($conn);
}
mysqli_close($conn);
?>
```

## Display

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "college");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
$sql = "SELECT * FROM students";
$result = mysqli_query($conn, $sql);
while ($row = mysqli_fetch_assoc($result)) {
    echo "ID: " . $row['id'] . "<br>";
    echo "Name: " . $row['name'] . "<br>";
    echo "Email: " . $row['email'] . "<br>";
    echo "Age: " . $row['age'] . "<br><br>";
}
mysqli_close($conn);
?>
```

## Update

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "college");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
$sql = "UPDATE students
        SET name = 'Hari', age = 22
        WHERE id = 1";
if (mysqli_query($conn, $sql)) {
    echo "Record updated successfully";
} else {
    echo "Error: " . mysqli_error($conn);
}
mysqli_close($conn);
?>
```

## Delete

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "college");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
$sql = "DELETE FROM students WHERE id = 1";
if (mysqli_query($conn, $sql)) {
    echo "Record deleted successfully";
} else {
    echo "Error: " . mysqli_error($conn);
}
mysqli_close($conn);
?>
```
