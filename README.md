# Ex04 Time Table
# Date:7/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My College Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #eef2f7;
            margin: 0;
            padding: 20px;
        }

        h1 {
            text-align: center;
            color: #263b68;
        }

        .subtitle {
            text-align: center;
            color: #666;
        }

        .day {
            background: white;
            margin: 20px auto;
            padding: 18px;
            border-radius: 12px;
            max-width: 900px;
            box-shadow: 0 3px 10px #0001;
        }

        .day h2 {
            color: #3159a5;
            border-bottom: 2px solid #3159a5;
            padding-bottom: 10px;
        }

        .class {
            background: #f2f6ff;
            border-left: 5px solid #3159a5;
            padding: 12px;
            margin: 12px 0;
            border-radius: 6px;
        }

        .class h3 {
            margin: 0 0 8px;
            color: #253d70;
        }

        .class p {
            margin: 5px 0;
            color: #555;
        }

        .event {
            border-left-color: #e69b35;
            background: #fff8eb;
        }

        .hostel {
            border-left-color: #27966d;
            background: #edfff6;
        }

        footer {
            text-align: center;
            padding: 20px;
            color: #666;
        }
    </style>
</head>

<body>

<h1>My College Timetable</h1>
<p class="subtitle">
    Saveetha Engineering College | December 2026
</p>

<div class="day">
    <h2>Monday - 7 December</h2>

    <div class="class">
        <h3>Mathematics for Artificial Intelligence</h3>
        <p>09:45 AM - 11:14 AM</p>
        <p>Lesson: Theory of Inference and Predicate Logic</p>
        <p>Activity: Validation and Evaluation Session</p>
        <p>Venue: 6682</p>
    </div>

    <div class="class">
        <h3>SCOT Mentor Meet</h3>
        <p>11:30 AM - 12:14 PM</p>
        <p>Activity: Academic Performance Review</p>
        <p>Venue: 2371</p>
    </div>

    <div class="class event">
        <h3>SCOT First-Year Individual Photographs</h3>
        <p>01:15 PM - 01:45 PM</p>
        <p>Venue: 0411</p>
    </div>

    <div class="class event">
        <h3>Module Assessment</h3>
        <p>03:00 PM - 04:29 PM</p>
        <p>Venue: 1731</p>
    </div>
</div>

<div class="day">
    <h2>Tuesday - 8 December</h2>

    <div class="class">
        <h3>Python Programming</h3>
        <p>08:00 AM - 09:29 AM</p>
        <p>Lesson: CIA 2</p>
        <p>Venue: 2653</p>
    </div>

    <div class="class">
        <h3>Engineering Mechanics and Product Development</h3>
        <p>09:45 AM - 11:14 AM</p>
        <p>Lesson: Part Orientation, Support Generation,
        Support Structure Design and Model Slicing</p>
        <p>Venue: 3682</p>
    </div>

    <div class="class">
        <h3>SCOT Mentor Meet</h3>
        <p>11:30 AM - 12:14 PM</p>
        <p>Venue: 2454</p>
    </div>

    <div class="class">
        <h3>Fundamentals of Web Application Development</h3>
        <p>01:15 PM - 02:44 PM</p>
        <p>Venue: 6732</p>
    </div>
</div>

<div class="day">
    <h2>Wednesday - 9 December</h2>

    <div class="class">
        <h3>Python Programming</h3>
        <p>08:00 AM - 09:29 AM</p>
        <p>Lesson: CIA 2</p>
        <p>Venue: 2653</p>
    </div>

    <div class="class">
        <h3>SCOT Mentor Meet</h3>
        <p>12:15 PM - 12:59 PM</p>
        <p>Venue: 2854</p>
    </div>

    <div class="class">
        <h3>Fundamentals of Web Application Development</h3>
        <p>03:00 PM - 04:29 PM</p>
        <p>Venue: 2451</p>
    </div>
</div>

<div class="day">
    <h2>Thursday - 10 December</h2>

    <div class="class">
        <h3>Communicative English</h3>
        <p>08:00 AM - 09:29 AM</p>
        <p>Venue: 4452</p>
    </div>

    <div class="class">
        <h3>Engineering Mechanics and Product Development</h3>
        <p>09:45 AM - 11:14 AM</p>
        <p>Lesson: Modal Practical</p>
        <p>Venue: 5483</p>
    </div>

    <div class="class">
        <h3>SCOT Mentor Meet</h3>
        <p>11:30 AM - 12:14 PM</p>
        <p>Venue: 2731</p>
    </div>

    <div class="class">
        <h3>Fundamentals of Web Application Development</h3>
        <p>01:15 PM - 02:44 PM</p>
        <p>Venue: 6732</p>
    </div>
</div>

<div class="day">
    <h2>Friday - 11 December</h2>

    <div class="class">
        <h3>Mathematics for Artificial Intelligence</h3>
        <p>08:00 AM - 09:29 AM</p>
        <p>Lesson: Determining Matrix Rank</p>
        <p>Activity: Coding Demonstration and Visual Walkthrough</p>
        <p>Venue: 6682</p>
    </div>

    <div class="class">
        <h3>SCOT Mentor Meet</h3>
        <p>11:30 AM - 12:14 PM</p>
        <p>Venue: 4482</p>
    </div>

    <div class="class">
        <h3>Basic Electrical, Electronics and Measurement Engineering</h3>
        <p>03:00 PM - 04:29 PM</p>
        <p>Lesson: Model Lab</p>
        <p>Venue: 3654</p>
    </div>
</div>

<div class="day">
    <h2>Saturday - 12 December</h2>

    <div class="class">
        <h3>Mathematics for Artificial Intelligence</h3>
        <p>08:00 AM - 09:29 AM</p>
        <p>Lesson: Graph Models and Path Analysis</p>
        <p>Activity: Lecture, Problem Solving and Quiz</p>
        <p>Venue: 3654</p>
    </div>

    <div class="class">
        <h3>Career Development Skills</h3>
        <p>09:45 AM - 11:14 AM</p>
        <p>Venue: 4331</p>
    </div>

    <div class="class">
        <h3>Communicative English</h3>
        <p>01:15 PM - 02:44 PM</p>
        <p>Venue: 3653</p>
    </div>
</div>

<div class="class hostel">
    <h3>Hostel Attendance</h3>
    <p>Every day: 07:30 PM - 05:59 AM</p>
    <p>Venue: Girls Hostel</p>
</div>

<footer>
    My College Timetable - 2026
</footer>

</body>
</html>
```
# OUTPUT
![alt text](<Screenshot 2026-12-07 223430-2.png>)
![alt text](<Screenshot 2026-12-07 223414-1.png>)
![alt text](<Screenshot 2026-12-07 223354-1.png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
