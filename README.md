# Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
## Date:1/12/26
## AIM

To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

## ALGORITHM

1. Create an HTML page.
2. Add a `<canvas>` element to create the drawing area.
3. Add a drop-down list to select the shape (Line, Rectangle, or Circle).
4. Obtain the canvas context using `getContext("2d")`.
5. Capture the starting coordinates when the mouse button is pressed (`mousedown`).
6. Capture the ending coordinates when the mouse button is released (`mouseup`).
7. Determine the selected shape from the drop-down list.
8. Draw the selected shape:
   - Use `moveTo()` and `lineTo()` for a line.
   - Use `strokeRect()` for a rectangle.
   - Use `arc()` for a circle.
9. Display the drawn shape on the canvas.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Drawing Application</title>

    <style>
        body {
            text-align: center;
            font-family: Arial;
            background-color: #f5f5f5;
        }

        h1 {
            color: black;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
            margin-top: 20px;
        }

        select, button {
            padding: 10px;
            margin: 10px;
        }
    </style>
</head>

<body>

    <h1>JavaScript Drawing Application</h1>

    <label>Select Shape:</label>

    <select id="shape">
        <option value="line">Line</option>
        <option value="circle">Circle</option>
    </select>

    <button onclick="clearCanvas()">Clear Canvas</button>

    <br>

    <canvas id="myCanvas" width="300" height="300"></canvas>

    <script>

        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        let startX, startY;
        let drawing = false;

        // Draw yellow smiley face
        function drawSmiley() {

            // Face
            ctx.beginPath();
            ctx.arc(150, 150, 100, 0, Math.PI * 2);
            ctx.fillStyle = "yellow";
            ctx.fill();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 4;
            ctx.stroke();

            // Left eye
            ctx.beginPath();
            ctx.arc(115, 120, 8, 0, Math.PI * 2);
            ctx.fillStyle = "black";
            ctx.fill();

            // Right eye
            ctx.beginPath();
            ctx.arc(185, 120, 8, 0, Math.PI * 2);
            ctx.fill();

            // Smiling mouth
            ctx.beginPath();
            ctx.arc(150, 145, 55, 0, Math.PI);
            ctx.lineWidth = 5;
            ctx.stroke();

        }

        // Display smiley face
        drawSmiley();

        // Mouse down event
        canvas.addEventListener("mousedown", function(e) {

            startX = e.offsetX;
            startY = e.offsetY;

            drawing = true;

        });

        // Mouse up event
        canvas.addEventListener("mouseup", function(e) {

            if (!drawing) return;

            let endX = e.offsetX;
            let endY = e.offsetY;

            ctx.beginPath();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 3;

            let selectedShape = document.getElementById("shape").value;

            // Draw Line
            if (selectedShape === "line") {

                ctx.moveTo(startX, startY);
                ctx.lineTo(endX, endY);
                ctx.stroke();

            }

            // Draw Circle
            else if (selectedShape === "circle") {

                let radius = Math.sqrt(
                    Math.pow(endX - startX, 2) +
                    Math.pow(endY - startY, 2)
                );

                ctx.arc(startX, startY, radius, 0, Math.PI * 2);
                ctx.stroke();

            }

            drawing = false;

        });

        // Clear Canvas
        function clearCanvas() {

            ctx.clearRect(0, 0, canvas.width, canvas.height);

        }

    </script>

</body>
</html>
```


## OUTPUT
![alt text](<Screenshot 2026-12-01 104125.png>)



## RESULT

A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.

