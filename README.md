# Ex09 Event Registration Web Application
## Date:12-12-2026
## Ref no.26018167

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
~~~

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea, #764ba2);
            min-height: 100vh;
            padding: 30px 15px;
        }

        .container {
            max-width: 950px;
            margin: auto;
            background: white;
            border-radius: 15px;
            overflow: hidden;
            display: flex;
            flex-wrap: wrap;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .event-info {
            background: #29245c;
            color: white;
            padding: 40px;
            flex: 1;
            min-width: 280px;
        }

        .event-info h1 {
            font-size: 32px;
            margin-bottom: 20px;
        }

        .event-info p {
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .event-info h3 {
            margin: 20px 0 10px;
            color: #f8cf65;
        }

        .registration {
            flex: 1;
            min-width: 280px;
            padding: 40px;
        }

        .registration h2 {
            color: #29245c;
            margin-bottom: 25px;
        }

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #333;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 7px;
            font-size: 15px;
        }

        textarea {
            resize: vertical;
        }

        button {
            width: 100%;
            padding: 14px;
            background: #6c55c9;
            color: white;
            border: none;
            border-radius: 7px;
            font-size: 17px;
            cursor: pointer;
        }

        button:hover {
            background: #49359e;
        }

        #success {
            display: none;
            color: green;
            margin-top: 15px;
            text-align: center;
            font-weight: bold;
        }

        @media(max-width: 600px) {
            .container {
                flex-direction: column;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <!-- Event Details -->
    <div class="event-info">
        <h1>TECH FEST 2026</h1>

        <p>
            Welcome to Tech Fest 2026!
            Join us for an exciting event filled
            with innovation, technology and creativity.
        </p>

        <h3>Event Details</h3>

        <p>📅 Date: 25 December 2026</p>
        <p>⏰ Time: 10:00 AM - 4:00 PM</p>
        <p>📍 Venue: College Auditorium</p>

        <h3>Highlights</h3>

        <p>✔ Technical Events</p>
        <p>✔ Coding Competition</p>
        <p>✔ Workshops</p>
        <p>✔ Certificates and Prizes</p>
    </div>

    <!-- Registration Form -->
    <div class="registration">

        <h2>Register Now</h2>

        <form id="registrationForm">

            <div class="form-group">
                <label>Full Name</label>
                <input type="text"
                       placeholder="Enter your name"
                       required>
            </div>

            <div class="form-group">
                <label>Email Address</label>
                <input type="email"
                       placeholder="Enter your email"
                       required>
            </div>

            <div class="form-group">
                <label>Phone Number</label>
                <input type="tel"
                       placeholder="Enter phone number"
                       pattern="[0-9]{10}"
                       required>
            </div>

            <div class="form-group">
                <label>College Name</label>
                <input type="text"
                       placeholder="Enter college name"
                       required>
            </div>

            <div class="form-group">
                <label>Select Event</label>
                <select required>
                    <option value="">Choose an event</option>
                    <option>Paper Presentation</option>
                    <option>Web Designing</option>
                    <option>Quiz Competition</option>
                    <option>Coding Competition</option>
                    <option>Workshop</option>
                </select>
            </div>

            <div class="form-group">
                <label>Additional Message</label>
                <textarea rows="3"
                          placeholder="Enter your message"></textarea>
            </div>

            <button type="submit">
                Submit Registration
            </button>

        </form>

        <p id="success">
            Registration submitted successfully!
        </p>

    </div>
</div>

<script>
    document.getElementById("registrationForm")
    .addEventListener("submit", function(event) {

        event.preventDefault();

        document.getElementById("success").style.display = "block";

        this.reset();
    });
</script>

</body>
</html>

~~~

## OUTPUT:
<img width="876" height="483" alt="Screenshot 2026-12-17 172117" src="https://github.com/user-attachments/assets/1433c068-d4b2-49a6-8727-f68b9abe7611" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
