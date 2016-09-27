# **Here are the errors we had/found in Arthur's code:** 
- ToolPath was never initialised so we got a null pointer in save_ang() for ages
- The pen wasn't registering that it was meant to lift up at the end of our drawing and move to another point so it would just draw a line from our drawing to the stopping point (this was due to the for loops in draw() (Drawing class) and in convert_drawing_to_angles() (ToolPath class) not checking the same points
- In the save_ang() method in the main class, it was calling UIFileChooser.open() not UIFileChooser.save()
- In the return PWM values methods, it was returning 0 constantly
- When we pressed the save path ang (or something) button, it would save a blank .txt file
- Another group who was using the same arm as us broke the arm so once Arthur had fixed it, everything needed to be re-calibrated and we had to redo drawings
- In our drawCircle() method, instead of generating 360 points to create one circle, it was drawing a very small number of points (9ish) for a circle, and then drawing the circle over and over again until 360 line segments had been drawn 
