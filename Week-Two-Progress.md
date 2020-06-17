**Things that we wanted done this week:**  

* Completing Challenge by 18 June
* Do testing for the Challenge code to see if it will work for different structure mazes.  
* Making sure individual logs are up to date and updated still 
* Clear communication on what we are doing and what is needed to be done next 
* Making sure that everyone is doing something that will help benefit the team and make it so that everyone is helping so 
  that we can get the result we want at the end 

**June 17th**

At the moment we have a working code for the challenge maze. However, it only works for challenge. Basic concept of the challenge code, is that it works by following the red wall. Robot will follow red wall until it sees another red wall within 50 pixels, when it does it will follow the new red wall. This works well with the given challenge maze. However, when we change the structure of the maze there were problems.

# Test 1 of Challenge Code

**New Maze**

<img width="445" alt="2020-06-17 (11)" src="https://user-images.githubusercontent.com/66412829/84845639-342fea00-b0a1-11ea-9100-6e097dd0c70d.png">

**Problem:** Problem was that since the robot was following the red wall, it follows the first red wall that comes into it's camera view and then when it comes in site of another red wall, it starts following the new one. This was one of the issue as when there are multiple random walls in the maze and in a sense not joined together as original maze was. The robot seem to keep changing the wall it follows, hence started to go around in a loop until it became stuck. This was not a problem with original maze as it was structured in a way it essentially guided the robot to the flag.

<img width="449" alt="2020-06-17 (12)" src="https://user-images.githubusercontent.com/66412829/84846067-16af5000-b0a2-11ea-80e8-6446590ae174.png"><img width="449" alt="2020-06-17 (6)" src="https://user-images.githubusercontent.com/66412829/84844049-9d156300-b09d-11ea-86c6-8a3367873276.png">

From the above pictures, you can see that robot goes into these parts of the maze unnecessarily. From my observation, whenever the Robot gets to a point where it cannot go any further (due to being at the end of the red wall and no other red wall in site), it always seems to turn left. This wasn't an issue in the original challenge maze as there was always a red wall to follow. However, it nearly managed to get to the flag but at the last turn, it faced the same problem and turned left (away from the flag). 

<img width="451" alt="2020-06-17 (14)" src="https://user-images.githubusercontent.com/66412829/84846627-50348b00-b0a3-11ea-9634-abb053d4e062.png">

**Need to Fix:**

* Fix the challenge code so that it can work for any maze
* Have one version of code that works for all 3 parts --> combine the challenge code into the main code

