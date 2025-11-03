# WDD
WDD practical

Experiment 1: Creating a Simple Web Page with HTML -->
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 1 - Simple HTML Page</title>
</head>
<body>
  <h1>This is a Heading</h1>
  <p>This is a paragraph.</p>
  <b>Bold Text Example</b><br>
  <i>Italic Text Example</i>
 <h2>Unordered List</h2>
  <ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
  </ul>
  <h2>Ordered List</h2>
  <ol>
    <li>Step 1</li>
    <li>Step 2</li>
    <li>Step 3</li>
  </ol>
</body>
</html>
<!-- Experiment 2: Formatting and Organizing Content on a Web Page -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Experiment 2 - Formatting Content</title>
  <style>
    table, th, td { border: 1px solid black; padding: 8px; border-collapse: collapse; }
    th { background-color: #f2f2f2; }
  </style>
</head>
<body>
  <h1>Welcome to My Sample Web Page</h1>
  <h2>Table Example</h2>
  <table>
    <tr><th>Name</th><th>Age</th><th>City</th></tr>
    <tr><td>John</td><td>20</td><td>Mumbai</td></tr>
    <tr><td>Alice</td><td>22</td><td>Delhi</td></tr>
  </table>
  <h2>Hyperlink Example</h2>
  <a href="https://www.wikipedia.org" target="_blank">Visit Wikipedia</a>
  <h2>Image Example</h2>
  <img src="example.jpg" alt="Sample Image" width="200">
  <h2>Lists</h2>
  <ol><li>Step 1</li><li>Step 2</li><li>Step 3</li></ol>
  <ul><li>Apple</li><li>Banana</li><li>Orange</li></ul>
</body>
</html>
<!-- Experiment 3: Designing an HTML Contact Form -->
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 3 - Contact Form</title>
</head>
<body>
  <h1>Contact Us</h1>
  <form action="submit.html" method="post">
    <label>Name:</label><input type="text" name="username" placeholder="Enter your name"><br>
    <label>Email:</label><input type="email" name="email" placeholder="Enter your email"><br>
    <label>Password:</label><input type="password" name="password"><br>
    <label>Gender:</label>
    <input type="radio" name="gender" value="male">Male
    <input type="radio" name="gender" value="female">Female<br>
    <label>Services:</label><br>
    <input type="checkbox" name="service" value="Web Design">Web Design<br>
    <input type="checkbox" name="service" value="SEO">SEO<br>
    <textarea name="message" rows="4" cols="30" placeholder="Your message here"></textarea><br>
    <input type="submit" value="Submit">
    <input type="reset" value="Reset">
  </form>
</body>
</html>
<!-- Experiment 4: Embedding Audio and Video in a Web Page -->
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 4 - Media Embedding</title>
</head>
<body>
  <h2>Audio Example</h2>
  <audio controls autoplay loop muted>
    <source src="sample.mp3" type="audio/mpeg">
    <source src="sample.ogg" type="audio/ogg">
    Your browser does not support the audio element.
  </audio>
  <h2>Video Example</h2>
  <video width="400" controls autoplay loop muted>
    <source src="video.mp4" type="video/mp4">
    <source src="video.ogg" type="video/ogg">
    Your browser does not support the video tag.
  </video>
</body>
</html>
<!-- Experiment 5: Applying CSS Styling to Web Pages -->
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 5 - CSS Styling</title>
  <style>
    body { background-color: #f9f9f9; font-family: Arial; }
    h1 { color: blue; text-align: center; }
    p { color: green; font-size: 16px; }
  </style>
</head>
<body>
  <h1>Welcome to CSS Example</h1>
  <p>This paragraph is styled using internal CSS.</p>
  <p style="color:red;">This paragraph uses inline CSS.</p>
</body>
</html>

<!-- External CSS (style.css)
body { background-color: lightyellow; }
h1 { color: blue; text-align: center; }
p { font-size: 16px; color: green; }
-->
<!-- Experiment 6: Web Page Layout using CSS Box Model and Positioning -->
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 6 - Box Model and Positioning</title>
  <style>
    .box {
      width: 300px;
      padding: 20px;
      border: 2px solid black;
      margin: 10px;
      position: relative;
      top: 15px;
      left: 30px;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>Box Model Example</h2>
    <p>This box uses padding, border, margin, and relative positioning.</p>
  </div>
</body>
</html>
<!-- Experiment 7: Designing a Multi-Page Website with Navigation -->
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 7 - Multi Page Site</title>
  <style>
    nav a { margin: 10px; padding: 5px 10px; text-decoration: none; background-color: lightblue; }
    nav a:hover { background-color: blue; color: white; }
  </style>
</head>
<body>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>
  <section id="home">
    <h1>Home Page</h1>
    <p>Welcome to my website.</p>
  </section>
  <section id="about">
    <h1>About Page</h1>
    <p>We are a web development team.</p>
  </section>
  <section id="contact">
    <h1>Contact Page</h1>
    <p>Email: info@example.com</p>
  </section>
</body>
</html>

<!-- Experiment 8: Implementing Basic JavaScript Programming --
<!DOCTYPE html>
<html>
<head>
  <title>Experiment 8 - JavaScript Basics</title>
  <script>
    // Arithmetic Operations
    var a = 10, b = 5;
    console.log("Sum: " + (a + b));
    console.log("Difference: " + (a - b));
    console.log("Product: " + (a * b));
    console.log("Quotient: " + (a / b));
 // Form Validation Function
    function validateForm() {
      var name = document.getElementById("name").value;
      if (name == "") {
        alert("Name must be filled out");
        return false;
      }
      return true;
    }

    // Events Example
    function showClick() { alert("Button clicked!"); }
    function hoverText() { console.log("Mouse hovered!"); }
  </script>
</head>
<body>
  <h2>JavaScript Validation</h2>
  <form onsubmit="return validateForm()">
    <input type="text" id="name" placeholder="Enter name">
    <input type="submit" value="Submit">
  </form>
  <button onclick="showClick()">Click Me</button>
  <p onmouseover="hoverText()">Hover over this text</p>
</body>
</html>

<!-- ===================================================== -->
<!-- Experiment 9: Creating and Executing PHP Scripts for Dynamic Content -->
<?php
// Basic Output
echo "<h2>Experiment 9 - PHP Basics</h2>";
echo "Hello, PHP!<br>";
// Handling Form Data
if(isset($_POST['username'])){
  $name = $_POST['username'];
  echo "Hello, " . $name . "<br>";
}
// Arrays and Loops
$fruits = array("Apple", "Banana", "Orange");
foreach($fruits as $f) {
  echo $f . "<br>";
}
?>
<!-- Experiment 10: Connecting PHP with MySQL and CRUD Operations -->
<?php
// Database Connection
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "testdb";
$conn = new mysqli($servername, $username, $password, $dbname);
if($conn->connect_error) die("Connection failed: " . $conn->connect_error);
// Create
$conn->query("INSERT INTO users (username, password) VALUES ('Alice', 'pass123')");
// Read
$result = $conn->query("SELECT * FROM users");
while($row = $result->fetch_assoc()) echo $row['username']."<br>";
// Update
$conn->query("UPDATE users SET password='newpass' WHERE username='Alice'");
// Delete
$conn->query("DELETE FROM users WHERE username='Alice'");
// Simple Login
session_start();
$user = $_POST['username'] ?? '';
$pass = $_POST['password'] ?? '';
$sql = "SELECT * FROM users WHERE username='$user' AND password='$pass'";
$result = $conn->query($sql);
if($result && $result->num_rows > 0) {
  $_SESSION['username'] = $user;
  echo "Login successful!";
} else {
  echo "Invalid credentials!";
}
?>
