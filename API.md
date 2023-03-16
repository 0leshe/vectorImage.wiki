# Base functions
## vetorImage.newCanvas(number:x, number:y, number:width, number:heigth, [table:shapes]) table:object
Creates canvas for your shapes. Return GUI object.
## vectorImage.loadShapes(string:path) table:shapes
Load shapes from file on path.
## find(table:shapes, string:name) table:result
Tries to find shape in table of shapes by its name.
Returns table of shape and its index:
`{shapes[i], index = i}`
# Canvas functions
## canvas:addShape(number:x, number:y, string:type, ...typeData, [string:name])
Adds shape to canvas.
Shapes types:
### Line
typeData is addShape(..., number:x2, number:y2, number:color)
### Rectangle
typeData is addShape(..., number:width, number:heigth, number:color)
### Ellipse
typeData is addShape(..., number:radiusX, number:radiusY, number:color)
## canvas:saveShapes(string:path) bool:success
Save all shapes of canvas to file on path
## canvas:loadShapes(string:path) bool:success
:oad all shapes of file on path to canvas directly, rewrite shapes.
## canvas:lower(number:index or string:name)
Letting down shape on lays, requires index of our shape in table or name of shape.
## canvas:upper(number:index or string:name)
Letting up shape on lays, requires index of our shape in table or name of shape.