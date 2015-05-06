Button class 

The button class is responsible for displaying and gathering inputs from the main menu buttons. When calling the button class, it will require the position of the button and the label of it, to create a button object. The most important method in the button class is the isClicked() method, because that will check the input from the user and return a true value if a certain button is pressed (therefore it can also trigger a corresponding action). Button class is first described with declaring variable such as. Firstly it is the size of the button, and then position of the button. We have added three different colours for the three possible status of the button (normal, selected, inactive). Made two boolean variables as seen below. They are pr default declared "true" and "false".

> public Input input = new Input(480); //Gets input from the user
> 	int sizeX = 200;
> 	int sizeY = 50;
> 	int posX = 240;
> 	int posY;
> 	Color buttonColor = new Color(0,200,100); //this one is grey scaled as pr default. 
> 	Color buttonColor2 = new Color(0,255,50);
> 	Color buttonColor3 = new Color(150,150,150);
> 	String label;
> 	boolean selectable = true;
> 	boolean isSelected = false;

Next comes the conditions. We have three conditions along with three buttons, with resume game, new game and quit. This is how the first top button on the screen look pr default.

if(selectable == true && isSelected == false){
				g.setColor(buttonColor); //the top button

Here we experience one of the conditions changing (isSelected = true), if the arrow of keyboard is on that button, the colour changes

else if(selectable == true && isSelected == true){
				g.setColor(buttonColor2); 

Again here we see the same change as above. 
else if(selectable == false){
				g.setColor(buttonColor3);

This is how our method looks like, which is the most important for now. What it implies is that if the conditions within the method is true, then an action is executed. The condition also implies that the user has to press down the "Enter" key, for the action to be executed. 
boolean isClicked(){
		if(isSelected == true && selectable == true && input.isKeyDown(Input.KEY_ENTER)){
			return true;
