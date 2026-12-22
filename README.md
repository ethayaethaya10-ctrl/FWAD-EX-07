EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML5 Canvas Shapes</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #141e30, #243b55);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            background: white;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            width: 90%;
            max-width: 700px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
        }

        h1 {
            color: #243b55;
            margin-bottom: 10px;
        }

        p {
            color: #555;
            margin-bottom: 20px;
        }

        canvas {
            background: #f5f8fc;
            border: 3px solid #243b55;
            border-radius: 10px;
            max-width: 100%;
            height: auto;
            display: block;
            margin: auto;
        }

        button {
            background: #2471a3;
            color: white;
            border: none;
            padding: 12px 20px;
            margin: 15px 5px 0;
            border-radius: 8px;
            font-size: 15px;
            cursor: pointer;
        }

        button:hover {
            background: #154360;
        }
    </style>
</head>

<body>

    <div class="container">
        <h1>HTML5 Canvas Shapes</h1>
        <p>Different Geometric Shapes Using JavaScript</p>

        <canvas id="myCanvas" width="600" height="400">
            Your browser does not support HTML5 Canvas.
        </canvas>

        <button onclick="drawShapes()">Draw Shapes</button>
        <button onclick="clearCanvas()">Clear Canvas</button>
    </div>

    <script>
        let canvas = document.getElementById("myCanvas");
        let ctx = canvas.getContext("2d");

        function drawShapes() {

            clearCanvas();

            // Draw Rectangle
            ctx.fillStyle = "#3498db";
            ctx.fillRect(30, 40, 120, 70);

            // Draw Circle
            ctx.beginPath();
            ctx.arc(250, 75, 45, 0, 2 * Math.PI);
            ctx.fillStyle = "#e74c3c";
            ctx.fill();

            // Draw Square
            ctx.fillStyle = "#2ecc71";
            ctx.fillRect(400, 35, 80, 80);

            // Draw Triangle
            ctx.beginPath();
            ctx.moveTo(80, 180);
            ctx.lineTo(30, 280);
            ctx.lineTo(130, 280);
            ctx.closePath();
            ctx.fillStyle = "#f1c40f";
            ctx.fill();

            // Draw Straight Line
            ctx.beginPath();
            ctx.moveTo(200, 220);
            ctx.lineTo(350, 220);
            ctx.strokeStyle = "#8e44ad";
            ctx.lineWidth = 5;
            ctx.stroke();

            // Draw Smiley Face
            ctx.beginPath();
            ctx.arc(480, 240, 65, 0, 2 * Math.PI);
            ctx.fillStyle = "#f39c12";
            ctx.fill();
            ctx.strokeStyle = "#333";
            ctx.lineWidth = 3;
            ctx.stroke();

            // Draw Eyes
            ctx.beginPath();
            ctx.arc(455, 225, 6, 0, 2 * Math.PI);
            ctx.arc(505, 225, 6, 0, 2 * Math.PI);
            ctx.fillStyle = "#222";
            ctx.fill();

            // Draw Smile
            ctx.beginPath();
            ctx.arc(480, 245, 30, 0.2 * Math.PI, 0.8 * Math.PI);
            ctx.strokeStyle = "#222";
            ctx.lineWidth = 4;
            ctx.stroke();
        }

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>
```

OUTPUT

<img width="1887" height="962" alt="image" src="https://github.com/user-attachments/assets/d3f0ae6f-d572-4475-ac57-aa2a4b2bcf11" />


RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
