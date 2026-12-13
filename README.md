# Ex07 Smiley Drawing using HTML5 Canvas
## Date:13/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
smiley.html

<html>
<head>
    <title>My Smiley</title>
</head>
<body bgcolor="lightyellow" align="center">
        <h1>BAVANA A(26018921)</h1>
        <h1>MY SMILEY</h1>
        <canvas id="Smiley" width="800" height="600"></canvas>
    <script>
        var x = document.getElementById("miley");
        var y = x.getContext("2d");
        y.beginPath();
        y.arc(350,250,140,0,2*Math.PI);
        y.fillStyle = "yellow";
        y.strokeStyle = "orange";
        y.lineWidth = 5;
        y.fill();
        y.stroke();
        y.beginPath();
        y.arc(300,210,18,0,2*Math.PI);
        y.fillStyle = "black";
        y.fill();
        y.beginPath();
        y.arc(400,210,18,0,2*Math.PI);
        y.fill();
        y.beginPath();
        y.arc(255,270,18,0,2*Math.PI);
        y.fillStyle = "pink";
        y.fill();
        y.beginPath();
        y.arc(445,270,18,0,2*Math.PI);
        y.fill();
        y.beginPath();
        y.arc(350,240,75,0.2,Math.PI-0.2);
        y.strokeStyle = "red";
        y.lineWidth = 6;
        y.stroke();
    </script>
</body>
</html>

```


## OUTPUT

webpage
![alt text](image.png)
![alt text](image-1.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
