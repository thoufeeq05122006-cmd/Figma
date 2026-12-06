# Ex09 Event Registration Web Application
# Date:04/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```

<html>
<head>
<title>Event Registration</title>
<style>
body{text-align:center;font-family:Arial;background:#eee}
form{background:white;padding:20px;width:300px;margin:auto}
input,select,button{padding:10px;margin:8px;width:90%}
button{background:blue;color:white;border:0}
</style>
</head>
<body>

<h2>EVENT REGISTRATION</h2>
<p>Register for our college event</p>

<form onsubmit="register(event)">
<input type="text" placeholder="Enter Your Name" required>

<input type="email" placeholder="Enter Email" required>

<input type="tel" placeholder="Phone Number" required>

<select required>
<option value="">Select Event</option>
<option>Technical Event</option>
<option>Workshop</option>
<option>Cultural Event</option>
</select>

<button type="submit">Register</button>
</form>

<p id="result"></p>

<script>
function register(e){
e.preventDefault();
document.getElementById("result").innerHTML=
"Registration Successful!";
}
</script>

</body>
</html>


```
# OUTPUT:

![alt text](<Screenshot 2026-12-06 205457.png>)

![alt text](<Screenshot 2026-12-06 205517.png>)

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
