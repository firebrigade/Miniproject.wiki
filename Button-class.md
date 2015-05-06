Button class 

Button class is first described with declaring variable such as. Firstly it is the size of the button, and then position of the button. We have added three different colours. Made two boolean variables as seen below. They are pr default declared "true" and "false".

public Input input = new Input(480); //Gets input from the user
	int sizeX = 200;
	int sizeY = 50;
	int posX = 240;
	int posY;
	Color buttonColor = new Color(0,200,100); //this one is grey scaled as pr default. 
	Color buttonColor2 = new Color(0,255,50);
	Color buttonColor3 = new Color(150,150,150);
	String label;
	boolean selectable = true;
	boolean isSelected = false;

Next comes the conditions. We have three conditions along with three buttons, with resume game, new game and quit. This is how the first top button on the screen look pr default.

if(selectable == true && isSelected == false){
				g.setColor(buttonColor); //the top button

Here we experience one of the conditions changing (isSelected = true), if the arrow of keyboard is on that button, the colour changes

else if(selectable == true && isSelected == true){
				g.setColor(buttonColor2); 


