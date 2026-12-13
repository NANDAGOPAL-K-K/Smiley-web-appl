# Ex07 Smiley Drawing using HTML5 Canvas
## Date:3/12/26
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
<html>

<head>

    <title>Angry Emoji Canvas</title>

    <style>
        body {
            text-align: center;
            font-family: Arial;
            background-color:aquamarine;}

        canvas {
            border: 2px solid blue;
            background-color: white;
            margin-top: 20px;}
    </style>

</head>

<body>

    <h2>Angry Emoji Drawing</h2>
    <canvas id="myCanvas" width="500" height="500">

    </canvas>

    <script>
        var c = document.getElementById("myCanvas");
        var ctx = c.getContext("2d");

        
        ctx.beginPath();
        ctx.arc(230, 230, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "orangered";
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = "black";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(200, 200, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        ctx.beginPath();
        ctx.arc(260, 200, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        ctx.beginPath();
        ctx.lineWidth = 6;
        
        ctx.moveTo(220, 180);
        ctx.lineTo(180,162);
       
        ctx.moveTo(280, 160);
        ctx.lineTo(240,178);
        ctx.stroke();

        
        ctx.beginPath();
        ctx.lineWidth = 5;
        ctx.arc(230, 290, 45, Math.PI, 2 * Math.PI);
        ctx.stroke();

    </script>

</body>

</html>

```


## OUTPUT
<img width="1920" height="1080" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/07e91c00-a986-4ad4-9c33-1d00d5009e37" />




## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
