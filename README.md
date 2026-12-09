# Ex09 Event Registration Web Application
## Date:09/12/2026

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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Velora | Event Registration</title>

    <link rel="stylesheet" href="style.css">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

    <nav class="navbar navbar-expand-lg">
        <div class="container">
            <a class="navbar-brand" href="#">velora.</a>

            <div class="ms-auto">
                <a href="#events" class="nav-link">Explore Events</a>
            </div>
        </div>
    </nav>

    <section class="hero text-center">
        <div class="container">
            <p class="subtitle">CREATE · CONNECT · CELEBRATE</p>
            <h1>Moments Worth<br>Remembering.</h1>
            <p>Discover exciting events and be part of something special.</p>
            <a href="#events" class="btn main-btn">Explore Events</a>
        </div>
    </section>

    <section id="events" class="container py-5">
        <div class="text-center mb-5">
            <p class="subtitle">WHAT'S HAPPENING</p>
            <h2>Upcoming Events</h2>
        </div>

        <div class="row g-4">

            <div class="col-md-4">
                <div class="event-card">
                    <div class="event-image image-one"></div>
                    <div class="p-4">
                        <p class="event-date">15 JANUARY 2027</p>
                        <h4>Creative Minds</h4>
                        <p>A creative workshop for curious minds.</p>
                        <button class="btn register-btn" onclick="registerEvent('Creative Minds')">Register Now</button>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="event-card">
                    <div class="event-image image-two"></div>
                    <div class="p-4">
                        <p class="event-date">22 JANUARY 2027</p>
                        <h4>Music Fest</h4>
                        <p>An evening filled with music and memories.</p>
                        <button class="btn register-btn" onclick="registerEvent('Music Fest')">Register Now</button>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="event-card">
                    <div class="event-image image-three"></div>
                    <div class="p-4">
                        <p class="event-date">30 JANUARY 2027</p>
                        <h4>Tech Connect</h4>
                        <p>Explore innovation, technology and ideas.</p>
                        <button class="btn register-btn" onclick="registerEvent('Tech Connect')">Register Now</button>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <section id="registration" class="registration-section">
        <div class="container text-center">
            <p class="subtitle">SAVE YOUR SPOT</p>
            <h2>Register for an Event</h2>

            <form id="registrationForm" class="registration-form">
                <input type="text" id="name" placeholder="Your Name" required>
                <input type="email" id="email" placeholder="Your Email" required>

                <select id="event" required>
                    <option value="">Choose an Event</option>
                    <option>Creative Minds</option>
                    <option>Music Fest</option>
                    <option>Tech Connect</option>
                </select>

                <button type="submit" class="btn main-btn">Complete Registration</button>
            </form>

            <p id="message"></p>
        </div>
    </section>

    <footer>
        <p>© 2026 Velora Events | Made with love.</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
```



## OUTPUT:


<img width="1920" height="1080" alt="Screenshot (263)" src="https://github.com/user-attachments/assets/b620b4ae-7b0c-4a4c-9dcd-1535e816316c" />
<img width="1920" height="1080" alt="Screenshot (264)" src="https://github.com/user-attachments/assets/aa7b5568-4072-4860-a60f-2573abc487a2" />
<img width="1920" height="1080" alt="Screenshot (265)" src="https://github.com/user-attachments/assets/ce07611f-cd01-4926-8f59-f964216d38cf" />



## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
