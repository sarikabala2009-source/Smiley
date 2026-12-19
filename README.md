# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 18/11/2026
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

<!DOCTYPE html>
<html>
<head>
    <title>Beautiful Smiley Drawing</title>

    <style>
        body {
            font-family: Arial;
            background-color: #eee0ff;
            text-align: center;
        }

        h2 {
            color: purple;
        }

        canvas {
            background: white;
            border: 3px solid purple;
            border-radius: 15px;
        }
    </style>
</head>

<body>

<h2>Smiley Drawing Using HTML5 Canvas</h2>

<canvas id="myCanvas" width="600" height="400">
</canvas>

<script>

let canvas = document.getElementById("myCanvas");
let ctx = canvas.getContext("2d");

// Draw Face
ctx.beginPath();
ctx.arc(300, 200, 145, 0, 2 * Math.PI);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.strokeStyle = "black";
ctx.lineWidth = 5;
ctx.stroke();

// Left Eye
ctx.beginPath();
ctx.arc(250, 165, 35, 0, 2 * Math.PI);
ctx.fillStyle = "white";
ctx.fill();
ctx.stroke();

// Right Eye
ctx.beginPath();
ctx.arc(350, 165, 35, 0, 2 * Math.PI);
ctx.fill();

// Blue Eyes
ctx.beginPath();
ctx.arc(250, 165, 23, 0, 2 * Math.PI);
ctx.fillStyle = "blue";
ctx.fill();

ctx.beginPath();
ctx.arc(350, 165, 23, 0, 2 * Math.PI);
ctx.fill();

// Black Pupils
ctx.beginPath();
ctx.arc(250, 165, 13, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();

ctx.beginPath();
ctx.arc(350, 165, 13, 0, 2 * Math.PI);
ctx.fill();

// Nose
ctx.beginPath();
ctx.arc(300, 215, 20, 0, 2 * Math.PI);
ctx.fillStyle = "red";
ctx.fill();
ctx.stroke();

// Smiling Mouth
ctx.beginPath();
ctx.arc(300, 200, 90, 0.25, Math.PI - 0.25);
ctx.lineTo(380, 215);
ctx.quadraticCurveTo(300, 330, 220, 215);
ctx.closePath();
ctx.fillStyle = "#550000";
ctx.fill();
ctx.strokeStyle = "black";
ctx.lineWidth = 4;
ctx.stroke();

// Red Tongue
ctx.beginPath();
ctx.arc(300, 260, 45, 0, Math.PI);
ctx.fillStyle = "red";
ctx.fill();

// Left Heart
function drawHeart(x, y) {
    ctx.beginPath();
    ctx.moveTo(x, y + 20);
    ctx.bezierCurveTo(x - 50, y - 10, x - 30, y - 50, x, y - 20);
    ctx.bezierCurveTo(x + 30, y - 50, x + 50, y - 10, x, y + 20);
    ctx.strokeStyle = "red";
    ctx.lineWidth = 5;
    ctx.stroke();
}

drawHeart(100, 180);
drawHeart(500, 180);

</script>

</body>
</html>



## OUTPUT
<img width="822" height="532" alt="Screenshot 2026-12-19 135925" src="https://github.com/user-attachments/assets/c5c1c0e4-eff3-4ff5-8bca-3a8fc467fe1b" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
