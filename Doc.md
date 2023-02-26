##create a scene  
******
Html :  
***
<script src="./Rs.min.js"></script>    
<script src="your custom file link"></script>  
***
Js :  
***
var screen = new Scene (width of scene, height of scene);  
screen.solidShader("black")  
screen.MKflex()  
screen.ScrollOff()  
***  
##create a geometry  
***
Js :  
var screen= new Scene (innerWidth, innerHeight);  
screen.solidShader("#000000");  
screen.MKflex()  
screen.Scrolloff()  

var box = new Cube(centerX,centerY,50,50,0,"red");  
function update(){  
frame ()  
clear (0,0, innerWidth, innerHeight)  
box.load()  
}  
update()










