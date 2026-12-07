# Ex04 Time Table
# Date:4/12/2026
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
```
<!DOCTYPE html>
<html>
<head>
    <title>Time Table</title>
    <style>
        body {
           
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0
        }
        img {
      width: 500px;
      height: auto;
      margin-bottom: 15px;
      
        }

        table.timetable {
            border-collapse: separate;
            text-align: center;
            width: 85%;
            max-width: 900px;
            font-size: 13px;
            background-color: #9e9e9e;
            border:4px outset
        }

        table.timetable th,table.timetable td {
            border: 1px solid #666666;
            padding: 8px;
            font-weight: bold;
            text-align: center;
        }

        
        table.timetable td {
            background-color: #00ffff;
        }

        
        table.timetable tr:first-child  th,
        table.timetable tr:first-child td,
        table.timetable tr td:first-child,
        table.timetable tr th:first-child {
            background-color: #ffff00;
        }
        .vertical-lunch{
            writing-mode: vertical-rl;
            text-orientation: upright;
            letter-spacing: 10px;
            font-size: 25px;
        }
        table.legend{
            border-color: black;
        }
    </style>
</head>
<body>
    
    
    <img src="saveetha logo.png" alt="Saveetha Engineering College">
    <h>SLOT TIME TABLE - ROSUN B(26019283)</h>
    <table class="timetable">
        <tr>
            <th>Day</th>
            <th>8:00-9:45</th>
            <th>10:00-11:15</th>
            <th>11:30-12:15</th>
            <th>12:15-1:15</th>
            <th>1:15-2:45</th>
            <th>3:00-4:30</th>
        </tr>
        <tr>
            <td>Monday</td>
            <td>FWAD</td>
            <td>DE</td>
            <td>mentor meet</td>
            <td rowspan="6" class="vertical-lunch">LUNCH</td>
            <td>JAPANESE</td></td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <td>Tuesday</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>mentor meet</td>
            
            <td>EMPD</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <td>Wednesday</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>mentor meet</td>
            
            <td>FREE SLOT</td>
            <td>PYTHON</td>
        </tr>
        <tr>
            <td>Thursday</td>
            <td>DE</td>
            <td>JAPANESE</td>
            <td>mentor meet</td>
            
            <td>EDM</td>
            <td>EMPD</td>
        </tr>
        <tr>
            <td>Friday</td>
            <td>EDM</td>
            <td>FREE SLOT</td>
            <td>mentor meet</td>
            
            <td>FREE SLOT</td>
            <td>PYTHON</td>
        </tr>
        <tr>
            <td>Saturday</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>mentor meet</td>
            
            <td>FWAD</td>
            <td>FREE SLOT</td>
        </tr>
    </table>
    <br>

<table border="3" cellspacing="2" cellpadding="6" align="center" width="780" class="legend">
    <tr>
        <th>S. No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>
    <tr>
        <td align="center">1.</td>
        <td align="center">19AI414</td>
        <td align="left">Fundamentals of Web Application Development (FWAD)</td>
    </tr>
    <tr>
        <td align="center">2.</td>
        <td align="center">19EE404</td>
        <td align="left">Digital Electronics (DE)</td>
    </tr>
    <tr>
        <td align="center">3.</td>
        <td align="center">19AI301</td>
        <td align="left">Python Programming (PYTHON)</td>
    </tr>
    <tr>
        <td align="center">4.</td>
        <td align="center">19AI302</td>
        <td align="left">Engineering Design and Modelling (EDM)</td>
    </tr>
    <tr>
        <td align="center">5.</td>
        <td align="center">19AI303</td>
        <td align="left">Engineering Mechanics and Product Development (EMPD)</td>
    </tr>
    <tr>
        <td align="center">6.</td>
        <td align="center">19GE624</td>
        <td align="left">Japanese (JAPANESE)</td>
    </tr>
</table>
</body>
</html>
```
# OUTPUT
![alt text](image.png)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
