# Ex07 Smiley Drawing using HTML5 Canvas
## Date:02-12-2026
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
smiley.html
```
<html>
<head>
    <title>Smiley</title>
    <style>
        canvas{
            border: 8px solid skyblue;
            border-radius: 15px;
        }
    </style>
</head>
<body>
    <canvas id="smily" height="600" width="600"></canvas>
    <script>
        var v= document.getElementById('smily');
        var ctr=v.getContext('2d');
        ctr.beginPath();
        ctr.arc(300,300,130,0,2*Math.PI);
        ctr.fillStyle="plum";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(245,270,30,0,2*Math.PI);
        ctr.fillStyle="lightblue";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(355,270,30,0,2*Math.PI);
        ctr.fillStyle="lightblue";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(300,320,65,0,Math.PI);
        ctr.fillStyle="lightpink";
        ctr.fill();
        ctr.font = "bold 25px Arial";
        ctr.fillStyle = "deeppink";
        ctr.fillText("SHAMINI B - 26016698", 140, 520);
    </script>
</body>
</html>


```

## OUTPUT
![alt text](<Screenshot (223).png>)
![alt text](<Screenshot (224).png>)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
