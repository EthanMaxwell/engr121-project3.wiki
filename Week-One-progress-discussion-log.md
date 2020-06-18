# Week one progress

**June 5th**

Make sure everyone can run the program on their computer. Ethan and Suvee have got their setup and are awaiting the others to see if they have done theirs and to see if they need help.

We got as many group members as we could together to get the planning done, unfortunately it wasn&#39;t the whole group, but we still managed to set ourselves milestones and complete the plan. We also got our GitHub fully setup, so we can move forward with the project.

# Plan for how core code will work:

The robot scans a line in front of it and saves it in an array so that it can be used later. If the pixel has high levels of color it will be considered white and part of the line. This should give us an array that tells us where the line is. We then need to make it detect if the white pixels are in the middle and adjust the speed of each wheel of the robot accordingly so that it stays on the line. To extend this to the completion all we need to do is make sure that the robot only detects the first white from the side, and it turns around if no line is found!

**June 10th** 
The whole group got together in a zoom call and we discussed how we are going to equally separate the work so that everyone is equally contributing to the team, we discussed the idea of everyone putting in their thoughts of how we are going to run the robot and what the code would look like. Then had got one person that is confident in coding/main coder to put some code together and it seems to work correctly. It is having some trouble but heading the right direction in what we want our robot to do, we will all have a go at trying to see how we can tweak and shape the code into what we want it to do. Thanks to Suveesthiga Sathiyaseelan for hosting the call for today. By the next call we hope to have done everything listed below.


## First Draft of Core Code

We chose this as our core as we realized, we can make it work for Completion by making couple of adjustments. 

```#include "robot.hpp"

int whiteDir(int* imageStrip){ // -1 for not found, 0 for left, 1 for right, 2 for already centered
	int whiteStart = -1;
	int whiteEnd = -1;
	for (int i = 0; i < cameraView.width; i++){
		if (imageStrip[i] == 1 && i != cameraView.width - 1){
			whiteStart = (whiteStart == -1) ? i : whiteStart;			
		} else if (whiteStart != -1){
			whiteEnd = i-1;
			if (((whiteStart + whiteEnd) / 2.0) > (cameraView.width / 2.0 - 2.5) && ((whiteStart + whiteEnd) / 2.0) < (cameraView.width / 2.0 + 2.5))
				return 2;
			else if ((whiteStart + whiteEnd) / 2.0 < (cameraView.width / 2.0))
				return 0;
			else
				return 1;
		}
	}
	return -1;
}

int* getImageStrip(ImagePPM image){
	int* strip = new int[image.width];
	int count = 1;
	int row = 99; // image.height / 2
	for (int i = row; i < (image.width * image.height); i+= image.height){
		int r = (int) get_pixel(image, row, count, 0);
		int g = (int) get_pixel(image, row, count, 1);
		int b = (int) get_pixel(image, row, count, 2);
		if (r >= 255 && g >= 255 && b >= 255){
			//std::cout << "we may have a white pixel?" << std::endl;
			strip[count-1] = 1;
		} else {
			strip[count-1] = 0;
		}
		count++;
	}
	std::cout << "Count: " << count << std::endl;
	return strip;
}

int main(){
	if (initClientRobot() !=0){
		std::cout<<" Error initializing robot"<<std::endl;
	}
	double vLeft = 10.0;
	double vRight = 10.0;
	double vMin = 2.5;
	double vMax = 10.0;
    takePicture();
    SavePPMFile("i0.ppm",cameraView);
    while(1){
		takePicture();
		int* imageStrip = getImageStrip(cameraView);
		//bool centered = imageStrip[(int) (cameraView.width / 2.0)] == 1;
		int dir = whiteDir(imageStrip);
		if (dir == 0){
			vLeft = vMin;
			vRight = vMax;
		} else if (dir == 1){
			vLeft = vMax;
			vRight = vMin;	
		} else if (dir == 2 || dir == -1){
			vLeft = 10;
			vRight = 10;
		}
		std::cout << "White pixel?" << imageStrip[(int) (cameraView.width / 2.0)] << std::endl;
		std::cout << "White dir" << whiteDir(imageStrip) << std::endl;
		std::cout << "Height: " << cameraView.height <<", " << "Width: " << cameraView.height << std::endl;
		setMotors(vLeft,vRight);   
		std::cout<<" vLeft="<<vLeft<<"  vRight="<<vRight<<std::endl;
		usl
eep(10);
  } //while

} // main 
```
**Testing Core Code**

After testing the Core robot five times in the Core course, we know that this was the path that the robot took every time...

The core robot follows a smooth pathing on top of the white line keeping the center of the robot on top of the white line through the whole journey. There are no problems with the robot as it stays on track, doesn’t turn or stop along the path, and reaches the end with the finish line flag in sight of the camera.

### Things that we wanted done

- **Commenting on Code**
- **Making sure individual logs are up to date and updated**
- **Completion Code somewhat finished (only few bugs to fix)**
- **Clear communication on what we are doing and what is needed to be done next**
- **Keeping this group progress log updated with anything that would benefit the entire group (major code breakthroughs, any 1 on 1 meetings to help fix anything etc.)**



**June 11****th****, are on track according to our plan?**

Everything is going according to the plan we made if we keep at this pace everything will entirely on time, and everything is going to be done by June 19th where the final check-ups will be finished, and we can polish our project to the standard that we want it at.   

The code that we have constructed is now able to do completion track now after only a couple of refinements and bug fixes. It also has been commented on now. The code could be better, but it does follow the line firmly, and I'm satisfied with it personally. As we wanted, we have managed to communicate as a group and produce the core and completion code by the end of June 11th. We also have managed to keep a record of much of our achievements on this document as well.   

So, we are achieving our planned milestones and are well on track to complete the project in a week. 

 

### Things that we wanted done

- **Commenting on Code**
- **Completing Challenge by 18 June.**
- **Making sure individual logs are up to date and updated still**
- **Clear communication on what we are doing and what is needed to be done next**
- **Making sure that everyone is doing something that will help benefit the team and make it so that everyone is helping so that we can get the result we want at the**


## Draft of combined Core and Completion Code

```
  
#include "robot.hpp"

/* Scans through the provided image strip to find were the center of the white line is
 * It goes through the array and finds were there white line starts and ends
 * It then returns a value based on were abouts it is relative to the center line
 * -1 for not found, 0 for left, 1 for right, 2 for already centered
*/
int whiteDir(int* imageStrip){
	int whiteStart = -1;//stores the starting column of the white line pixel block
	int whiteEnd = -1;//stores the starting column of the white line pixel block
	for (int i = 0; i < cameraView.width; i++){//cheak through array for white pixels
		if (imageStrip[i] == 1 && i != cameraView.width - 1){
			whiteStart = (whiteStart == -1) ? i : whiteStart;//first time a white pixel is found it must be the start of line			
		}
		else if (whiteStart != -1){//end of the line has been found
			whiteEnd = i-1;
			double lineCol = (whiteStart + whiteEnd) / 2.0;//column number of the line
			std::cout<<lineCol<<" out of "<<cameraView.width;
			if (lineCol > (cameraView.width / 2.0 - 5) && lineCol < (cameraView.width / 2.0 + 5)){
				return 2;//already on course
			}
			else if ((whiteStart + whiteEnd) / 2.0 < (cameraView.width / 2.0)){
				return 0;//robot must go left
			}
			else{
				return 1;//robot must go right
			}
		}
	}
	return -1;//no white pixels found in the array
}

/* When given an image it will process it into an array
 * It takes a strip through the middle of the image
 * Then returns it as an array of 1 for white pixels
 * and 0 for nonwhite pixels
*/

int* getImageStrip(ImagePPM image){
	int* strip = new int[image.height];
	int row = 99; // image.height / 2
	for (int i = 0; i < (image.height); i++){
		int white = (int) get_pixel(image, row, i, 3);
		if (white >= 255){
			//std::cout << "we may have a white pixel?" << std::endl;
			strip[i] = 1;
		} else {
			strip[i] = 0;
		}
		std::cout<<strip[i];
	}
	return strip;
}

int main(){
	if (initClientRobot() !=0){
		std::cout<<" Error initializing robot"<<std::endl;
	}
	double vLeft = 10.0;//left wheel speed
	double vRight = 10.0;//right wheel speed
	double vMin = 10.0;//min wheel speed
	double vMax = 20.0;//max wheel speed
	int noLineCount = 0;//amount of frames in a row with no white line
    while(1){
		takePicture();
		int* imageStrip = getImageStrip(cameraView);
		int dir = whiteDir(imageStrip);
		if(dir != -1){
			noLineCount = 0;
		}
		if (dir == 0){//make the robot turn left
			vLeft = vMin;
			vRight = vMax;
		} else if (dir == 1){//make the robot turn right
			vLeft = vMax;
			vRight = vMin;	
		} else if (dir == 2){//make the robot drive straight
			vLeft = vMax;
			vRight = vMax;
		} else if (dir == -1){//make the robot turn on the spot
			noLineCount++;//increase count for amount of frames with no white line
			if(noLineCount > 7){//if seven frames without white line then turn around
				vLeft = -vMax;
				vRight = vMax;
			}
		}
		setMotors(vLeft,vRight);
		delete(imageStrip);//delete the image strip array
		std::cout<<" vLeft="<<vLeft<<"  vRight="<<vRight<<std::endl;
  } //while

} // main 
```

**June 13th** 

Finished testing of the core robot and everything works smoothly and there are no errors to do with that maze, also finished testing of the completion robot there are some errors to do with the near the end part of the maze that needs to be fixed but it will be fixed before we start the challenge code. 

**June 14th**

Error that were found in completion were fixed

**Testing Completion Code**

After testing the completion robot five times in the completion course, we know that this was the path that the robot took every time...

The completion robot follows a smooth pathing next to the white line hugging the left side of the as the robot comes to the dead-end line; it does not go down the dead-end and turns right, hugging that left-hand side. Everything is still smooth as it makes another right turn hugging the side still when it gets to the end of the white line it does go down the trick path, but as soon as the camera sees that there is no more of the white line, it turns around and goes straight back on track. It makes a right turn and goes straight when it gets to the corner of that straight line the camera doesn’t see the white line anymore, forcing it to turn around making it take the course in reverse. After the robot turns around and goes back the way it came, it gets to the corner that it just came from and turns back around again forcing the robot to be stuck on that straight line turning around back and forth. After turning back and forth, the robot finally detects the line, but it detects the wrong white line and starts going back the way it came from going back to the start of the maze. When the robot goes back to the beginning, we can see the same error with the robot going back and forth at the first right corner going down the dead-end path and then turning around then going back up the line then turning around. This error with the robot not detecting the line and turning around can be seen a lot mostly at the start and towards the end of the maze on the short length white lines. But eventually, the robot does get to the end where the camera does see the finish line flag. 
