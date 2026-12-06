This is a utility maximizer based on a Cobb-Douglas model. 

# Important assumption made for the program

For the sake of precision, let's assume that the goods are fractional i.e. I can buy 1.5 or 1.3 or 2.888 units of something. The reason being is the program is meant to be as precise as possible, and rounding to an integer decreases precision. We don't want, however, to have a lot of decimal places, so it was decided to have at most 3 decimal places for each final answer produced by the program. One could argue that decimal answers do not make sense, but the user can easily round down/round up the program's outputs as he/she sees fit, depending on each situation. Once again, the idea is to get a reasonable precision in the final answer.

# Libraries
The libraries used for this project are sympy, matplotlib, and numpy.

# Use of AI
I commented the lines where I used AI with ###, explaining exactly what AI help me figure out. It was not much, but I needed  help to understand some features of the libraries I used.

Specifically, I used AI to:

1). Help me access the solutions to the system of equations need to get the ideal bundle of goods

Accessing the solutions to the system of equations done in sympy was very confusing for me. AI told me to set dict = TRUE to be able to use such solutions. For some reason, this returned a list containing a dictionary with the solutions to the system of equations \[\{'x': answer, 'y' : answer\}\]. AI also helped me figure this out. 

2). Visualization of the Cobb-Douglas Function and the constraint function in a 3D grid

Visualization was harder than expected. I did not plan to use numpy at first, but it was useful to create the 3D grid in which the surface of the Cobb-Douglas function and the constraint function where going to be graphed. AI helped me to format each axis properly, both for the surface (Cobb-Douglas Function) and the line (constraint function). Another thing that was causing trouble was the question of how to project the line to the surface so that the visualization looked more precise. This was done by using the formatted x and y axes for the constraint function as inputs for the Cobb-Douglas function, as suggested by AI. Other than this, AI helped me zoom out the picture to avoid having the z-axis label cut off and display the labels in the top of the grid.

# Lagrange multiplier setback

Besides figuring out how the sympy, matlplotlib, and numpy work, the method of Lagrange multipliers that I intended to use initially was not included in the final version, despite it being used for pretty much all the earlier versions. This is because, for some reason, the system of equations yielded by this approach required that the user valued the most expensive good more than the cheapest one. If this did not happen, then the program would freeze (there were no errors, the program simply froze). Of course, it is perfectly possible that people prefer cheaper goods over more expensive ones. For this reason, I had to use the alternative method that consists of finding the marginal rate of substitution (MRS), setting it equal to the ratio of the prices, and elaborating a system of equations with the budget constraint. The only disadvantage that this method has with respect to Lagrange is that the latter provides information about the additional satisfaction obtained by increasing the budget by 1 currency unit. The final version does not have this feature because the Lagrange multipliers method caused problems in the program. 

# Sources that helped a lot in the development of this project

Cobb-Douglas example: https://youtu.be/gQJqe8HNp50 & https://youtu.be/BXa_VjbqvjM & https://youtu.be/GBadhYtljIo

Systems of equations in sympy: https://youtu.be/bvyv9mtPrYk

Langrange multpliers in python (even though I did not use them in the final version): https://youtu.be/mIAOWXspcvY

Try-Except: https://youtu.be/V_NXT2-QIlE

Visualization with matplotlib: https://youtu.be/50SuwWnIJxM & https://youtu.be/_bBSgvixkOc & https://youtu.be/3jLzG5hUSMc & https://matplotlib.org/stable/index.html

# Video Presentation

https://youtu.be/Rf0u3rGdSmc
