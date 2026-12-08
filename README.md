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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>CAMU Student Timetable</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">

    <style>
        body {
            background: #f1f5f9;
            font-family: Arial, sans-serif;
        }

        .heading {
            background: #0d6efd;
            color: white;
            padding: 25px;
            text-align: center;
            border-radius: 10px;
        }

        .table th {
            background: #212529;
            color: white;
            text-align: center;
            vertical-align: middle;
            padding: 15px;
        }

        .table td {
            text-align: center;
            vertical-align: middle;
            padding: 15px;
            min-width: 130px;
        }

        .day {
            font-weight: bold;
            background: #e2e8f0 !important;
        }

        .crypto {
            background: #cfe2ff !important;
            color: #084298;
        }

        .web {
            background: #d1e7dd !important;
            color: #0f5132;
        }

        .cprogram {
            background: #fff3cd !important;
            color: #664d03;
        }

        .reasoning {
            background: #f8d7da !important;
            color: #842029;
        }

        .lunch {
            background: #e9ecef !important;
            font-weight: bold;
        }

        footer {
            background: #212529;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

<div class="container my-5">

    <div class="heading mb-4">
        <h2>CAMU STUDENT PORTAL</h2>
        <h5>2026 - 2027 | ODD SEMESTER</h5>
        <p class="mb-0">Weekly Class Timetable</p>
    </div>

    <div class="card shadow">

        <div class="card-body">

            <h4 class="text-center mb-4">
                December 6 - 12, 2026
            </h4>

            <div class="table-responsive">

                <table class="table table-bordered table-hover">

                    <thead>
                        <tr>
                            <th>Time</th>
                            <th>Sunday</th>
                            <th>Monday</th>
                            <th>Tuesday</th>
                            <th>Wednesday</th>
                            <th>Thursday</th>
                            <th>Friday</th>
                            <th>Saturday</th>
                        </tr>
                    </thead>

                    <tbody>

                        <tr>
                            <td class="day">8 AM - 9 AM</td>
                            <td>-</td>
                            <td class="crypto" rowspan="2">
                                Cryptography
                            </td>
                            <td class="crypto" rowspan="2">
                                Cryptography
                            </td>
                            <td class="crypto" rowspan="2">
                                Cryptography
                            </td>
                            <td>-</td>
                            <td class="crypto" rowspan="2">
                                Cryptography
                            </td>
                            <td class="web" rowspan="2">
                                Fundamentals of Web Application
                            </td>
                        </tr>

                        <tr>
                            <td class="day">9 AM - 10 AM</td>
                            <td>-</td>
                            <td>-</td>
                        </tr>

                        <tr>
                            <td class="day">10 AM - 11 AM</td>
                            <td>-</td>
                            <td class="web" rowspan="2">
                                Fundamentals of Web Application
                            </td>
                            <td class="web" rowspan="2">
                                Fundamentals of Web Application
                            </td>
                            <td class="cprogram" rowspan="2">
                                Fundamentals of C Programming
                            </td>
                            <td class="cprogram" rowspan="2">
                                Fundamentals of C Programming
                            </td>
                            <td>-</td>
                            <td class="cprogram" rowspan="2">
                                Fundamentals of C Programming
                            </td>
                        </tr>

                        <tr>
                            <td class="day">11 AM - 12 PM</td>
                            <td>-</td>
                            <td>-</td>
                        </tr>

                        <tr>
                            <td class="day">12 PM - 1 PM</td>
                            <td colspan="7" class="lunch">
                                BREAK
                            </td>
                        </tr>

                        <tr>
                            <td class="day">1 PM - 2 PM</td>
                            <td>-</td>
                            <td>-</td>
                            <td class="web" rowspan="2">
                                Fundamentals of Web Application
                            </td>
                            <td>-</td>
                            <td class="reasoning" rowspan="2">
                                Reasoning Ability
                            </td>
                            <td>-</td>
                            <td class="reasoning" rowspan="2">
                                Reasoning Ability
                            </td>
                        </tr>

                        <tr>
                            <td class="day">2 PM - 3 PM</td>
                            <td>-</td>
                            <td>-</td>
                            <td>-</td>
                            <td>-</td>
                        </tr>

                    </tbody>

                </table>

            </div>

        </div>
    </div>

</div>

<footer>
    Carlton Maximus 212225040052
</footer>

</body>
</html>
```


## OUTPUT:

<img width="1298" height="1010" alt="image" src="https://github.com/user-attachments/assets/8133a3d3-e55c-40f4-8f4a-e5cbd0f14083" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
