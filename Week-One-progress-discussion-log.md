# Week one progress

**June 5th**

Make sure everyone can run the program on their computer. Ethan and Suvee have got their setup and are awaiting the others to see if they have done theirs and to see if they need help.

We got as many group members as we could together to get the planning done, unfortunately it wasn&#39;t the whole group, but we still managed to set ourselves milestones and complete the plan. We also got our GitHub fully setup, so we can move forward with the project.

# Plan for how core code will work:

The robot scans a line in front of it and saves it in an array so that it can be used later. If the pixel has high levels of color it will be considered white and part of the line. This should give us an array that tells us where the line is. We then need to make it detect if the white pixels are in the middle and adjust the speed of each wheel of the robot accordingly so that it stays on the line. To extend this to the completion all we need to do is make sure that the robot only detects the first white from the side, and it turns around if no line is found!

**June 10th** 
The whole group got together in a zoom call and we discussed how we are going to equally separate the work so that everyone is equally contributing to the team, we discussed the idea of everyone putting in their thoughts of how we are going to run the robot and what the code would look like. Then had got one person that is confident in coding/main coder to put some code together and it seems to work correctly. It is having some trouble but heading the right direction in what we want our robot to do, we will all have a go at trying to see how we can tweak and shape the code into what we want it to do. Thanks to Suveesthiga Sathiyaseelan for hosting the call for today. By the next call we hope to have done everything listed below.

# Some of the Draft Codes for Core:
## Final Core Code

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
		usleep(10);
  } //while

} // main 
```


### Things that we wanted done

- **Commenting on Code**
- **Making sure individual logs are up to date and updated**
- **Completion Code somewhat finished (only few bugs to fix)**
- **Clear communication on what we are doing and what is needed to be done next**
- **Keeping this group progress log updated with anything that would benefit the entire group (major code breakthroughs, any 1 on 1 meetings to help fix anything etc.)**


**June 11****th****, are on track according to our plan?**

The code that we have constructed is now able to do completion track now after only a couple of refinements and bug fixes. It also has comments on it now. The code could be better, but it does follow the line closely and I&#39;m satisfied with it personally. Like we wanted we have managed to communicate as a group and produce the core and completion code by the end of June 11th. We also have managed to keep a record of much of our achievements on this document as well.

So, we are achieving our planned milestones and are well on track to complete the project in a week&#39;s time.

**June 13th** 

Testing of the competition robot has been completed and some concerns have been found to do with the completion course that will be sure to be fixed as soon as possible.  

 