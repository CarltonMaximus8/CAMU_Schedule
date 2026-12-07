# Ex08 CAMU Schedule using Bootstrap
## Date:02-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```

{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>Saveetha Carlton Maximus A Slot Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f1f4fa;
        }

        /* College Image */
        .banner img {
            width: 100%;
            height: 220px;
            object-fit: contain;
            display: block;
            background: white;
        }

        /* Header */
        header {
            background: #be111d;
            color: white;
            text-align: center;
            padding: 20px;
        }

        header h1 {
            margin: 0;
        }

        header p {
            margin-bottom: 0;
        }

        h2 {
            color: #c81022;
            text-align: center;
            margin: 25px;
        }

        /* Timetable Container */
        .container {
            width: 95%;
            margin: 20px auto;
            overflow-x: auto;
            background: white;
            padding: 15px;
            border-radius: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: center;
            background: white;
        }

        th {
            background: #b51010;
            color: white;
            padding: 16px;
        }

        td {
            padding: 16px;
            border: 1px solid #ddd;
        }

        tr:nth-child(even) {
            background: #eaf1ff;
        }

        tr:hover {
            background: #d5e4ff;
        }

        .break {
            background: #aa4848;
            color: white;
            font-weight: bold;
        }

    </style>
</head>

<body>

    <!-- COLLEGE IMAGE -->
    <div class="banner">
        <img src="{% static 'myapp/Saveetha.jpeg' %}"
             alt="Saveetha Engineering College">
    </div>

    <!-- HEADER -->
    <header>
        <h1>STUDENT SLOT TIMETABLE</h1>
        <p>Saveetha Engineering College</p>
    </header>

    <!-- TIMETABLE -->
    <div class="container">

        <h2>Weekly Class Timetable</h2>

        <table>
            <tr>
                <th>Day</th>
                <th>Slot 1</th>
                <th>Slot 2</th>
                <th>Slot 3</th>
                <th>Break</th>
                <th>Slot 4</th>
                <th>Slot 5</th>
            </tr>

            <tr>
                <td>Monday</td>
                <td>Cryptography</td>
                <td>Web</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Tuesday</td>
                <td>Cryptography</td>
                <td>Web</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Web</td>
                <td>C Programming</td>
            </tr>

            <tr>
                <td>Wednesday</td>
                <td>Cryptography</td>
                <td>C Programming</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Thursday</td>
                <td>Free Class</td>
                <td>C Programming</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Reasoning Ability</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Friday</td>
                <td>Cryptography</td>
                <td>Free Class</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

        </table>

    </div>

</body>
</html>
```


## OUTPUT:

![Uploading Screenshot 2026-12-07 230710.png…]()

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
