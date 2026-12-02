# Task-2-web

<!DOCTYPE html>
<html>
<head>
    <title>Contact Form</title>
    <style>
        body {
            font-family: Arial;
            background: #eaf2f8;
        }
        .container {
            width: 350px;
            margin: 50px auto;
            background: white;
            padding: 25px;
            border-radius: 10px;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            box-sizing: border-box;
        }
        button {
            background: blue;
            color: white;
            padding: 10px;
            border: none;
            width: 100%;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Contact Us</h2>
    <form>
        <input type="text" placeholder="Enter Name" required>
        <input type="email" placeholder="Enter Email" required>
        <input type="text" placeholder="Enter Subject">
        <textarea placeholder="Your Message"></textarea>
        <button type="submit">Submit</button>
    </form>
</div>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Form Validation</title>
</head>
<body>

<h2>Registration Form</h2>

<form onsubmit="return validateForm()">
    Name:
    <input type="text" id="name"><br><br>

    Email:
    <input type="text" id="email"><br><br>

    Password:
    <input type="password" id="password"><br><br>

    <button type="submit">Register</button>
</form>

<p id="message"></p>

<script>
function validateForm() {
    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;
    let password = document.getElementById("password").value;

    let pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    if (name.trim() === "") {
        alert("Please enter your name");
        return false;
    }

    if (!pattern.test(email)) {
        alert("Enter a valid email");
        return false;
    }

    if (password.length < 6) {
        alert("Password must be at least 6 characters");
        return false;
    }

    document.getElementById("message").innerHTML =
        "Registration Successful!";

    return false;
}
</script>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>Responsive Layout</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial;
}

nav {
    display: flex;
    justify-content: space-around;
    background: #222;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
}

.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
    padding: 20px;
}

.box {
    background: #3498db;
    color: white;
    padding: 40px;
    text-align: center;
    border-radius: 8px;
}

@media (max-width: 600px) {
    nav {
        flex-direction: column;
        gap: 15px;
        align-items: center;
    }

    .container {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Services</a>
    <a href="#">Contact</a>
</nav>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
</div>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
<title>To Do List</title>

<style>
body {
    font-family: Arial;
    background: #eee;
    text-align: center;
}

.container {
    background: white;
    width: 350px;
    margin: 50px auto;
    padding: 20px;
    border-radius: 10px;
}

input {
    padding: 10px;
    width: 65%;
}

button {
    padding: 10px;
    background: green;
    color: white;
    border: none;
    cursor: pointer;
}

li {
    padding: 10px;
    margin: 8px;
    background: #ddd;
    list-style: none;
}

.delete {
    background: red;
    margin-left: 10px;
}
</style>
</head>

<body>

<div class="container">
    <h2>My To-Do List</h2>

    <input type="text" id="task"
    placeholder="Enter your task">

    <button onclick="addTask()">Add</button>

    <ul id="list"></ul>
</div>

<script>
function addTask() {
    let input = document.getElementById("task");
    let value = input.value.trim();

    if (value === "") {
        alert("Please enter a task");
        return;
    }

    let li = document.createElement("li");
    li.textContent = value;

    let btn = document.createElement("button");
    btn.textContent = "Delete";
    btn.className = "delete";

    btn.onclick = function() {
        li.remove();
    };

    li.appendChild(btn);

    document.getElementById("list").appendChild(li);

    input.value = "";
}
</script>

</body>
</html>
