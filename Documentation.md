# Welcome to the gc.js wiki!

Below is the documentation for all the functions, variable, etc

## Functions

_**clearScreen()**_: Clears the screen.

_**background (color)**_: Fill the screen with (color)

_**drawCircle, circle (x, y, radius, fillColor, [strokeColor], [settings])**_: Draws a circle at (x, y) with a (radius) and (fillColor). Optionally (strokeColor) and (settings)

_**drawRing, ring (x, y, radius, strokeColor, [thickness])**_: Draws a ring at (x, y) with a (radius) and a (strokeColor). Optionally a (thickness)

_**drawRectangle, rectangle, rect (x, y, width, height, fillColor, [strokeColor], [settings])**_: Draws a rectangle at (x, y) with (width, height) and (fillColor). Optionally (strokeColor) and (settings)

_**drawTriangle, triangle, tri (x1, y1, x2, y2, x3, y3, fillColor, [strokeColor], [settings])**_: Draws a triangle with vertices (x1, y2), (x2, y2), (x3, y3) and a (fillColor). Optionally (strokeColor) and (settings)

_**drawTriangleEquilateral, triangleEq (x, y, radius, fillColor, [strokeColor], [settings])**_: Draws a equilateral triangle at (x, y) with a (radius), which is the distance from the center to one of the vertices, and a (fillColor). Optionally (strokeColor) and (settings)

_**drawRegularPolygon, regPolygon (x, y, radius, vertices, fillColor, [strokeColor], [settings])**_: Draws a regular polygon at (x, y) with a (radius), which is the distance from the center to one of the vertices, a number of (vertices) and (fillColor). Optionally (strokeColor) and (settings)

_**drawEllipse, ellipse, oval (x, y, width, height, fillColor, [strokeColor], [settings])**_: Draws a ellipse at (x, y) with a (width) and (height) and a (fillColor). Optionally (strokeColor) and (settings)

_**preloadImage (source)**_: Preloads a image with (source) as argument. Put this in a function called "preload". Images can then be drawn with the same (source)

_**drawImage, image, picture (source, x, y, width, height, [settings])**_: Renders a image with specified (source) at (x, y) with a (width) and a (height). Optionally (settings). Image should be preloaded beforehand with "_preloadImage_"

_**imageReadPixel (source, x, y)**_: Get the color of a pixel in image with (source) at index (x, y)

_**drawLine, line (x1, y1, x2, y2, strokeColor, [settings]) or (p1, p2, strokeColor, [settings])**_: Draws a line from either (x1, y1) to (x2, y2) or from (p1) to (p2) with a (strokeColor). Optionally (settings)

_**drawPoint, point (x, y)**_: Draws a black dot a (x, y). Good for testing instead of having to use "circle"

_**drawText, text (text, x, y, fontSize, fillColor, [strokeColor], [settings])**_: Renders (text) at (x, y) with specified (fontSize) and (fillColor). Optionally (strokeColor) and (settings)

_**drawPolygon, polygon (vertexPositions, fillColor, [strokeColor], [settings])**_: Draws a shape with specified (vertexPositions) and (fillColor). Optionally (strokeColor) and (settings). (vertexPositions) is structured like this: [{x: 0, y: 0}, {x: 10, y: 0}, etc...]

_**gradient (startColor, endColor, radius, [settings])**_: Returns a gradient with (startColor), (endColor) and (radius). Optionally (settings). **THIS FUNCTION IS WIP!**

_**beginShape ()**_: Creates a new drawing context, equivalent of using _ctx.beginPath()_

_**moveTo (x, y)**_: Alias for _ctx.moveTo(x, y)_

_**lineTo (x, y)**_: Alias for _ctx.lineTo(x, y)_

_**curveTo (x1, y1, x2, y2)**_: Alias for _ctx.quadraticCurveTo(x1, y1, x2, y2)_

_**closeShape ()**_: Alias for _ctx.closePath()_

_**renderShape (fillColor, [strokeColor], [settings])**_: Can be used together with _beginShape, moveTo, lineTo, curveTo and closeShape_ to render the shape. This function gets called by _drawRectangle, drawCircle etc_ to render them

_**updatePixelData ()**_: Reads every pixel on the canvas and stores it in an internal array

_**updatePixel (x, y, r, g, b, a)**_: Updates a pixels color (r, g, b, a) in the pixel array at (x, y)

_**readPixel (x, y)**_: Reads the color of a pixel at (x, y) in the pixel array. Returns an array: [r, g, b, a]

_**renderPixelData ()**_: Renders all pixels from the pixel array back to the canvas

_**getDistance, distance (x1, y1, x2, y2) or (p1, p2)**_: Returns the shortest distance between (x1, y1) and (x2, y2) or (p1) and (p2) in pixels

_**getAngle, (x1, y1, x2, y2, [settings]) or (p1, p2, [settings])**_: Returns the angle in radians between (x1, y1) and (x2, y2) or between (p1) and (p2). Angle mode can be changed from radians to degrees by setting settings to {angleMode: "DEG"} or {angleMode: "DEGREES"}

_**random (min, [max])**_: Returns a random float number between (min) and (max) or a random float number between 0 and (min)

_**randomInt (min, [max])**_: Returns a random int between (min) and (max) or a random int between 0 and (min)

_**randomArray (array)**_: Returns a random element from an (array)

_**canvasToURL ()**_: Returns a base64 address of the canvas

_**canvasToImage ()**_: Returns the canvas as an image

_**downloadCanvasPNG ([filename])**_: Downloads the canvas as an png image with optional (filename)

_**createArray (n, length)**_: Returns a (n) dimensional array thats (length)^n 

_**isKeyPressed, getKey (key)**_: Return either true or false depending on if the (key) is being pressed. (key) is either the keycode or the key name

## Variables

_**mouse**_: Contains the x and y position of the mouse and which button is being pressed (left, middle or right)

_**mouseX**_: The x position of the mouse

_**mouseY**_: The y position of the mouse

_**touch**_: Contains the x and y position of the touch, if the screen is being touched (touching) and an array of all touches (touches)