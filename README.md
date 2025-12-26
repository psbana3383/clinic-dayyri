# clinic-dayyri
Aapna customer hisab
<?php
// Connect to database
$conn = new mysqli("localhost", "username", "password", "accounts_db");

// Form submission
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    $mobile = $_POST['mobile'];
    $balance = $_POST['balance'];

    $sql = "INSERT INTO customers (name, mobile, balance) VALUES ('$name', '$mobile', '$balance')";
    if ($conn->query($sql) === TRUE) {
        echo "Customer added!";
    }
}
?>
<!-- HTML Form -->
<form method="post">
    Name: <input type="text" name="name"><br>
    Mobile: <input type="text" name="mobile"><br>
    Balance: <input type="number" name="balance"><br>
    <input type="submit">
</form>
