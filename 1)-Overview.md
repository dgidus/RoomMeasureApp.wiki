# Introduction
This tutorial explores features of the iOS Core Motion framework through a simple demonstration app.  
   
The Core Motion framework is a set of tools provided by Apple that allows developers to access the motion-related data found on various hardware sensors in an iOS device. This includes data such as: 
   
•	Acceleration from the Accelerometer  
•	Relative rotation and angular velocity from the Gyroscope  
•	Altitude and pressure from the Altimeter  
•	Pedometer data abstracted from a combination of sensors  
  
It’s possible to get both “raw” sensor data (data exactly as it’s registered by a hardware sensor, and “abstracted” sensor data (data filtered and cleaned by some process Apple has created). For example, the accelerometer provides raw acceleration data which includes acceleration due to gravity. Since most use-cases require just the acceleration due to the user moving their phone, there is a cleaned version where – by some process or algorithm hidden from a developer using Core Motion – gravity has been filtered out. Utilizing motion data is no longer a gimmick reserved for apps that allow a user to tip and pour a virtual beer. Today, motion data enables state-of-the-art games, allows anyone to learn more about their physical health, and streamlines user experience. 
   
The demonstration app utilizing Core Motion in this tutorial will be referred to as the “RoomMeasure” app. The RoomMeasure app utilizes the accelerometer and altimeter on an iPhone to calculate horizontal and vertical distances. More specifically, the RoomMeasure app allows a user to walk the perimeter of a room in their home to measure the room’s length and width. Further, the height of the walls in the room can be measured by having the user lift their phone from the floor to the ceiling.   
  
The ideal use-case for such an app is for someone who needs room measurements for things like the amount of paint needed for a wall or the amount of carpet needed to cover the floor. Those looking to renovate or those who have recently moved in or out of their home will find this app useful. An iPhone is more common than a tape measurer!  
  
# How to Use the App
A user opening RoomMeasure is presented with the main measurement screen. The segment UI object allows the user to switch between measuring a room’s length, width, and height:  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/16cd752e-4a08-45be-87bc-fb31cf0ae157)
    
With “Length” selected and upon pressing “Start”, the user is greeted with an instructional alert telling them to place their phone in their pocket and horizontal measurement beings:  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/485a9934-4f91-4c66-a3e4-2ca95e6428a0)  
  
The user places their phone in their pocket and walks the length of a room in their home. The app uses accelerometer data abstracted as pedometer data and converts that into a distance in meters. The user then retrieves their phone from their pocket and presses “Stop”, measurement ends, and the calculated distance is presented on the screen:  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/90ae543c-48a4-4ea4-8c40-55162209a9f6)  
  
There is a helpful cube UI element with proximal labels that give visual feedback to the user. As length is collected, the length measurement is displayed along the bottom of the cube. This is repeated for width and height:  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/feb52c83-09fa-46a1-8a91-a168cd902903)  
  
The user can also access a “Choose Units” screen where the units can be switched from meters to feet:  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/8a61e6d8-8067-4f0f-9834-2befd031be04)    
    
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/3ace0aeb-c78e-4993-8268-bca64bca1dea)
  