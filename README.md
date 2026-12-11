# Ex04 Time Table
## Date: 5/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Slot Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 30px;
            background-color: #f5f7fa;
        }

        h1, h2 {
            text-align: center;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px auto;
            background-color: white;
        }

        th, td {
            border: 1px solid #333;
            padding: 12px;
            text-align: center;
        }

        th {
            background-color: #dbeafe;
        }

        .lunch {
            background-color: #fff0c2;
            font-weight: bold;
        }

        .free {
            color: #555;
        }
    </style>
</head>
<body>

    <h1>Slot Timetable — YOUR NAME (YOUR ROLL NO.)</h1>

    <table>
        <tr>
            <th>Day</th>
            <th>8–10</th>
            <th>10–12</th>
            <th>12–1</th>
            <th>1–3</th>
            <th>3–5</th>
        </tr>

        <tr>
            <th>Monday</th>
            <td class="free">Free Slot</td>
            <td>Web App</td>
            <td class="lunch" rowspan="6">L<br>U<br>N<br>C<br>H</td>
            <td>Python</td>
            <td class="free">Free Slot</td>
        </tr>

        <tr>
            <th>Tuesday</th>
            <td class="free">Free Slot</td>
            <td>Statistics</td>
            <td>English</td>
            <td class="free">Free Slot</td>
        </tr>

        <tr>
            <th>Wednesday</th>
            <td class="free">Free Slot</td>
            <td class="free">Free Slot</td>
            <td>Mentor</td>
            <td class="free">Free Slot</td>
        </tr>

        <tr>
            <th>Thursday</th>
            <td>Machine</td>
            <td>Statistics</td>
            <td>English</td>
            <td class="free">Free Slot</td>
        </tr>

        <tr>
            <th>Friday</th>
            <td>Machine</td>
            <td>Python</td>
            <td>C Program</td>
            <td class="free">Free Slot</td>
        </tr>

        <tr>
            <th>Saturday</th>
            <td>Statistics</td>
            <td>C Program</td>
            <td class="free">Free Slot</td>
            <td>Web App</td>
        </tr>
    </table>

    <h2>Subject Details</h2>

    <table>
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td>1</td>
            <td>4S3-1</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td>2</td>
            <td>4V1-2</td>
            <td>Communication English</td>
        </tr>
        <tr>
            <td>3</td>
            <td>4I3-1</td>
            <td>Introduction to Machine Learning</td>
        </tr>
        <tr>
            <td>4</td>
            <td>4L1-1</td>
            <td>Fundamentals of C Programming</td>
        </tr>
        <tr>
            <td>5</td>
            <td>4M3-1</td>
            <td>Statistics and Numerical Methods</td>
        </tr>
        <tr>
            <td>6</td>
            <td>6J1-1</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>
    </table>

</body>
</html>
```

## OUTPUT
![alt text](<Screenshot 2026-12-09 210531.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
