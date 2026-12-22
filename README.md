# Ex08 Event Registration Web Application
## Date:22.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
### index.html 
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>TechFest 2027</title>
      <link rel="stylesheet" href="style.css">
    </head>
    <body>
      <header>TechFest 2027</header>
      <main>
        <h1>Learn. Build. Compete.</h1>
        <p>Join our annual college technology festival</p>
        <div class="cards">
          <div class="card"><h3>Hackathon</h3><p>Build an idea in 24 hours</p></div>
          <div class="card"><h3>Workshop</h3><p>Hands-on web design</p></div>
          <div class="card"><h3>Tech Quiz</h3><p>Test your knowledge</p></div>
        </div>
        <a class="button" href="register.html">Register Now</a>
      </main>
      <footer>Designed by Adhithi S</footer>
    </body>
    </html>
### register.html
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Register</title>
      <link rel="stylesheet" href="style.css">
    </head>
    <body>
      <header>TechFest 2027</header>
      <main>
        <h2>Event Registration</h2>
        <form action="success.html">
          <label>Full Name <input type="text" required></label>
          <label>Email <input type="email" required></label>
          <label>Phone Number <input type="tel" pattern="[0-9]{10}" title="Enter 10 digits" required></label>
          <label>College <input type="text" required></label>
          <label>Select Event
            <select required>
              <option value="">Choose</option>
              <option>Hackathon</option>
              <option>Workshop</option>
              <option>Tech Quiz</option>
            </select>
          </label>
          <button class="button" type="submit">Register</button>
        </form>
      </main>
      <footer>Designed by Adhithi S</footer>
    </body>
    </html>
### success.html 
      <!DOCTYPE html>
      <html lang="en">
      <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Registered</title>
        <link rel="stylesheet" href="style.css">
      </head>
      <body>
        <header>TechFest 2027</header>
        <main>
          <div class="card">
            <div class="tick">✓</div>
            <h2>Registration Successful!</h2>
            <p>Your seat has been reserved.</p>
            <a class="button" href="index.html">Back to Home</a>
          </div>
        </main>
        <footer>Designed by Adhithi S</footer>
      </body>
      </html>

### syle.css
    body { margin: 0; min-height: 100vh; display: flex; flex-direction: column;
      font-family: Inter, Arial, sans-serif; background: #f5f3ff; color: #1f2937; text-align: center; }
    header { background: #4f46e5; color: white; padding: 40px; font-size: 36px; font-weight: bold; }
    main { flex: 1; padding: 30px 20px; }
    .cards { display: flex; flex-wrap: wrap; justify-content: center; gap: 30px; margin: 40px 0; }
    .card { background: white; border: 1px solid #ddd6fe; border-radius: 16px; padding: 25px; width: 240px; }
    .cards h3 { color: #4f46e5; }
    main > .card { width: auto; max-width: 450px; margin: 30px auto; }
    form { max-width: 420px; margin: auto; display: flex; flex-direction: column; gap: 14px; text-align: left; }
    input, select { display: block; width: 100%; box-sizing: border-box; margin-top: 6px; padding: 12px;
      border: 1px solid #d1d5db; border-radius: 8px; font-size: 16px; background: white; }
    .button { display: inline-block; background: #4f46e5; color: white; padding: 15px 50px; border: none;
      border-radius: 10px; font-size: 18px; font-weight: bold; text-decoration: none; cursor: pointer; }
    .tick { width: 80px; height: 80px; margin: auto; border-radius: 50%; background: #16a34a;
      color: white; font-size: 48px; line-height: 80px; }
    footer { padding: 20px; color: #6b7280; }
## OUTPUT:
<img width="1228" height="871" alt="image" src="https://github.com/user-attachments/assets/c71943ec-d0b7-45e5-ad87-d52f7ac1946f" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
