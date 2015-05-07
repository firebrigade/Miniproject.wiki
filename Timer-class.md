The timer class 
In the timer class we have two variables of double data type. These are as following : 

>       double msSeconds; //The duration of the timer in milliseconds
> 	double startTime; //The time when the timer was started

The method comes as following which where msSecond has now been defined by 

>             Timer(double tempSeconds){
>		msSeconds = tempSeconds * 1000; //Initializing the time value of the timer

Then comes the void, which has the function called startTime, it is declared with the a System method, and it returns the current time in millis

void start(){
		startTime = System.currentTimeMillis(); //Storing the start time

Next we have a boolean method with a condition, which basically asks if the condition is being fulfilled, if the startTime and msSeconds are less than or equal to System.currentTimeMillis, then the timer has finished.
 
>               boolean triggering(){
>		if(startTime+msSeconds <= System.currentTimeMillis()){ //If the current time equals the duration >                plus the start time, then the timer has finished
>			return true;
>		}
>		else{
>			return false;

This increases the time when dropping blocks - makes the timer go faster

void changeTimerTime(double tempSeconds){ //Changing the timer's duration (used when dropping the block)
		msSeconds = tempSeconds * 1000;

This shows how the timer is 100 msSeconds ahead of the current time. This means that it wont trigger.

	void pause(){
		msSeconds += 100;


