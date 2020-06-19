**Things that we wanted done this week:**  

* Completing Challenge by 18 June
* Do testing for the Challenge code to see if it will work for different structure mazes.  
* Making sure individual logs are up to date and updated still 
* Clear communication on what we are doing and what is needed to be done next 
* Making sure that everyone is doing something that will help benefit the team and make it so that everyone is helping so 
  that we can get the result we want at the end 

## June 17th

At the moment we have a working code for the challenge maze. However, it only works for challenge. Basic concept of the challenge code, is that it works by following the red wall. Robot will follow red wall until it sees another red wall within 50 pixels, when it does it will follow the new red wall. This works well with the given challenge maze. However, when we change the structure of the maze there were problems.
# First Draft of Challenge Code

``` 
#include "robot.hpp"


/* Scans through the provided image strip to find were the center of the white line is
 * It goes through the array and finds where there red wall starts and ends
 * It then returns a number of the collumn with were the center of the red wall is
*/
double redDir(int* imageStrip){
	int redStart = -1;//stores the starting column of the red line pixel block
	int redEnd = -1;//stores the starting column of the red line pixel block
	for (int i = 0; i < cameraView.width*0.75; i++){//cheak through array for red pixels but ingore the last quarter
		if (imageStrip[i] == 1 && i != cameraView.width - 1){
			redStart = (redStart == -1) ? i : redStart;//first time a red pixel is found it must be the start of line
		}
		else if (redStart != -1){//end of the line has been found
			redEnd = i-1;
			return (redStart + redEnd) / 2.0;//robot must go left
		}
	}
	return -1;//no red pixels found in the array
}

/* When given an image it will process it into an array
 * It takes a strip through the middle of the image
 * Then returns it as an array of 1 for red pixel
 * and 0 for nonred pixels
 * As a extra it will ingore the first wall if a second one is
 * found with 50 pixels
*/

int* getImageStrip(ImagePPM image, int row, int gape){
	int* strip = new int[image.height];
	int start = 0;//start of the non red pixels past first block of red
	for (int i = 0; i < image.height; i++){
		int red = (int) get_pixel(image, row, i, 0);
		int green = (int) get_pixel(image, row, i, 1);
		int white = (int) get_pixel(image, row, i, 3);
		if (red >= 255 && green < 250){
			//std::cout << "we may have a white pixel?" << std::endl;
			strip[i] = 1;
			start = i;
		} 
		else {
			strip[i] = 0;
		}
		if(start + gape > i){//if there is another red wall less then 50 red pixels after then the first
			if(red >= 255 && green < 250){
				for(int j = 0; j < start; j++){
					strip[j] = 0;//remove the first red line
				}
			}
		}
		std::cout<<strip[i];//print the strip
	}
	return strip;
}

int main(){
	if (initClientRobot() !=0){
		std::cout<<" Error initializing robot"<<std::endl;
	}
	//Constent values used
	const double vMax = 20.0;//max wheel speed
	const double turnSpeed = 10;//The speed of inner wheel while truning to fine a wall
	const double turnMupli = 0.5;//The muliplier for how much to turn per pixel of desired position
	const double wallDist = 34.0;//The distance the robot left most vision and the wall it's following
	const int row = 80;//The row of the image that the robot will see
	const int gape = 20;//The largest possable gap between to red wall for the left wall to be ignored.
	const int contStrght= 16;//The number of frames the robot contines straight after losing a wall
	
	int noLineCount = 0;//amount of frames in a row without a wall
	
    while(1){
		takePicture();//Get the picture
		double vLeft = vMax;//left wheel speed
		double vRight = vMax;//right wheel speed
		int* imageStrip = getImageStrip(cameraView, row, gape);//form the image strip
		double dir = redDir(imageStrip);//find the dirction to turn the robot
		if(dir != -1){//if robot is follwing a wall reset the time spent not follwing a wall
			noLineCount = 0;
		}
		if (dir > 0 && dir <= wallDist){//make the robot turn left
			dir = wallDist - dir;
			vLeft = vMax-dir*turnMupli;//turn left based of how far off desired position
			vRight = vMax;
		}
		else if (dir > 0){//make the robot turn right
			dir = dir-wallDist;//remove the value that was added to signify a right turn
			vLeft = vMax;
			vRight = vMax-dir*turnMupli;//turn right based of how far off desired position
		}
		else if(dir = -1){//no wall was found
			noLineCount++;//increase count for amount of frames with no no wall
			if(noLineCount > contStrght){//if somany frames without following a wall turn left to try and refind the wall
				vLeft = turnSpeed;
				vRight = vMax;
			}
			else{//if the wall hasn't been lost for so many frames, keep going straight so you don't hit it when robot turns
				vLeft = vMax;
				vRight = vMax;
			}
		}
		setMotors(vLeft,vRight);
		delete(imageStrip);//delete the image strip array
		std::cout<<" vLeft="<<vLeft<<"  vRight="<<vRight<<std::endl;
  } //while

} // main
```
# Test to see if the Robot can find the flag in any maze 
## Test 1 of Challenge Code

**Original Maze**

After testing the challenge robot five times in the challenge course, we know that this was the path that the robot took every time...

The robot took a steady path through the maze following where the maze was taking it the robot did not run into any walls and was taking a steady path down after taking the first right turn it keeps going down the maze keeping a steady path when it reaches the end of it, it turns right then goes straight and makes another right going up the maze then makes a left and then another left. Everything is smooth and perfect so far it goes straight down and makes a u turn at the end and goes through the gap and down towards and flag and then goes on a straight path to the flag.

**New Maze 1**
```
size,900,700
back,grass-texture.png
curve,255,255,255,10,100,200,100
wall,255,0,0,150,25,875,25
wall,255,0,0,875,24,875,675
wall,255,0,0,875,675,180,675
wall,255,0,0,25,175,426,175 
wall,255,0,0,425,175,425,375
wall,255,0,0,25,525,25,175
wall,255,0,0,180,675,180,305
wall,255,0,0,426,255,600,255
wall,255,0,0,600,255,600,525
wall,255,0,0,750,25,750,500
wall,255,0,0,300,675,300,500
image,50,550,finish.png
```
<img width="445" alt="2020-06-17 (11)" src="https://user-images.githubusercontent.com/66412829/84845639-342fea00-b0a1-11ea-9100-6e097dd0c70d.png">

**Problem:** Problem was that since the robot was following the red wall, it follows the first red wall that comes into it's camera view and then when it comes in site of another red wall, it starts following the new one. This was one of the issue as when there are multiple random walls in the maze and in a sense not joined together as original maze was. The robot seem to keep changing the wall it follows, hence started to go around in a loop until it became stuck. This was not a problem with original maze as it was structured in a way it essentially guided the robot to the flag.

<img width="449" alt="2020-06-17 (12)" src="https://user-images.githubusercontent.com/66412829/84846067-16af5000-b0a2-11ea-80e8-6446590ae174.png"> <img width="449" alt="2020-06-17 (6)" src="https://user-images.githubusercontent.com/66412829/84844049-9d156300-b09d-11ea-86c6-8a3367873276.png">

From the above pictures, you can see that robot goes into these parts of the maze unnecessarily. From my observation, whenever the Robot gets to a point where it cannot go any further (due to being at the end of the red wall and no other red wall in site), it always seems to turn left. This wasn't an issue in the original challenge maze as there was always a red wall to follow. However, it nearly managed to get to the flag but at the last turn, it faced the same problem and turned left (away from the flag). 

<img width="451" alt="2020-06-17 (14)" src="https://user-images.githubusercontent.com/66412829/84846627-50348b00-b0a3-11ea-9634-abb053d4e062.png">

**Need to Fix:**

* Fix the challenge code so that it can work for any maze
* Have one version of code that works for all 3 parts --> combine the challenge code into the main code

## June 18th
Challenge code has been combined with the main code. As, of right now we have one code which works very well with all the original mazes of core, completion and challenge. Conducted testing with the new Maze 1, but it still ran into the same problem at the last turning point. But after having discussion with Ethan and also analyzing the program, I realized that the robot does try to make a right turn but then turn left. I think this is due to the gap at the last turning point being too narrow. I believe it's a structural mistake, by reducing the height of that wall by 10 pixel, the robot was able to turn that point and reach the flag. I believe it would be good to conduct at least one more test with a different maze.

## Test 2 of Challenge Code
**New Maze 2**

```size,900,700
back,grass-texture.png
curve,255,255,255,10,100,200,100
wall,255,0,0,150,25,875,25
wall,255,0,0,875,24,875,675 
wall,255,0,0,875,675,25,675 
wall,255,0,0,25,400,700,400
wall,255,0,0,250,25,250,175 
wall,255,0,0,250,300,250,400 
wall,255,0,0,450,150,450,300 
wall,255,0,0,600,200,875,200 
wall,255,0,0,450,300,450,500 
wall,255,0,0,440,500,700,500 
wall,255,0,0,250,675,250,550 
image,50,550,finish.png 
```

<img width="451" alt="2020-06-18 (2)" src="https://user-images.githubusercontent.com/66412829/84964121-5ab45a80-b15f-11ea-85b3-8f5f8ba68a27.png">

**Observation**

Code seems to work quite well, however robot does not take the direct route to the flag, but it's mainly due to the code using red wall as the guide. However, from the testing it does always seem to find the flag.

## Things to do:
* Refine the code
* Have a meeting to finalize everything

## Other Issues 

Our robot was keep flashing when we ran the program, so we just added drawRobot(); in the drawAll() method of server3.cpp, that seem to fix the issue.

## Server3.cpp Code

```
int drawAll(){
	globalWindow.clear();
	cameraWindow.clear();
    drawMaze(); // draw without robot
    drawRobot(); //we just added this in
	globalWindow.display();
    getCameraView(); // get camera view
	drawRobot();
	globalWindow.display(); // draw with robot
    cameraWindow.display();	
    return 1;
```

## Final Meeting 

We went over and finalized our code as well as reviewing everything on the GitHub repository to ensure that we have everything up and completed on it and we are all happy with it. We do have a spike in commits today but that is mainly due to us deleting stuff from the repository as we only wanted to have robot.cpp and README file in there. After us all deliberating over the testing and functionality of the code we have decided that it very good and we are satisfied to hand it in. We have managed get all 3 part of the code done and met all the deadline we set for ourselves.

# June 19th

We didn't realize that we had to do the following things:
- In instructions include how to set up MinGW compiler
- Upload all the files require to make the robot run
Now the instructions has been updated, and we also decided to upload our version of AVC_Win10.zip folder which contains our code "robot.cpp". In instructions, we explained the 2 method of going about getting this program to run.
1. Our original which is to download the AVC_Win10.zip file from the website and so on.
2. Download the zip file from our GitHub repository. 
The instructions has been updated, so you can follow either one of the method.
This has caused our commits in the past day to jump, but that was just all the little refining changes we made to our readme.md that we had to make as we were never told exactly what to do until now! But now we have completed all the required element.