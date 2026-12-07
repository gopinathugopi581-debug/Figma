# Ex09 Event Registration Web Application
# Date:07-12-2026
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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Event Registration</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f1f5f9;
      color: #1e293b;
    }

    header {
      padding: 22px;
      text-align: center;
      color: white;
      background: #2563eb;
    }

    main {
      width: min(92%, 600px);
      margin: 35px auto;
      padding: 28px;
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 16px #00000015;
    }

    h2 { margin-top: 0; }

    label {
      display: block;
      margin: 16px 0 6px;
      font-weight: bold;
    }

    input, select {
      width: 100%;
      padding: 11px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      font-size: 16px;
    }

    button {
      width: 100%;
      margin-top: 22px;
      padding: 12px;
      border: 0;
      border-radius: 6px;
      color: white;
      background: #2563eb;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover { background: #1d4ed8; }

    #message {
      margin-top: 16px;
      color: #15803d;
      font-weight: bold;
    }

    footer {
      padding: 16px;
      text-align: center;
      color: #64748b;
    }
  </style>
</head>
<body>
  <header>
    <h1>Annual Tech Event 2026</h1>
    <p>Learn, connect, and explore new ideas.</p>
  </header>

  <main>
    <h2>Register for the Event</h2>
    <form id="registrationForm">
      <label for="name">Full name</label>
      <input id="name" name="name" type="text" required>

      <label for="email">Email address</label>
      <input id="email" name="email" type="email" required>

      <label for="phone">Phone number</label>
      <input id="phone" name="phone" type="tel"
             pattern="[0-9]{10}" placeholder="10-digit phone number" required>

      <label for="ticket">Ticket type</label>
      <select id="ticket" name="ticket" required>
        <option value="">Choose a ticket</option>
        <option value="standard">Standard</option>
        <option value="student">Student</option>
        <option value="vip">VIP</option>
      </select>

      <button type="submit">Submit Registration</button>
    </form>

    <p id="message" role="status"></p>
  </main>

  <footer>© 2026 Annual Tech Event</footer>

  <script>
    const form = document.getElementById("registrationForm");
    const message = document.getElementById("message");

    form.addEventListener("submit", function (event) {
      event.preventDefault();

      if (!form.checkValidity()) {
        form.reportValidity();
        return;
      }

      const name = document.getElementById("name").value.trim();
      message.textContent = `Thank you, ${name}! Your registration was received.`;
      form.reset();
    });
  </script>
</body>
</html>
```

# OUTPUT:
<img width="1873" height="1002" alt="image" src="https://github.com/user-attachments/assets/56fa3ed1-b353-4799-99d6-069e0225859c" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
