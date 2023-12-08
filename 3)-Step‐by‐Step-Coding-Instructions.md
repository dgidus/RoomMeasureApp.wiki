# Step 1: Create a New Xcode Project  

Open Xcode and create a new project:  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/a3d0bb78-3f10-434e-b7ef-5eb6707200c9)
  
Choose "App" and click "Next":
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/91fcdceb-44a3-4f19-8b9b-a6cd6d308622)
  
Create a name and organization identifier for your app:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/708cefef-59a7-425c-8f9e-16185ead23d3)
  

Once created, be sure to set the Minimum Deployment for your app as iOS 16.0:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/e0b51cf0-665f-4831-a699-6655bd249fd5)
  
Click on the "Main" storyboard file and your Xcode project should now look similar to this:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/81a55196-838c-46cc-953c-b42d6e0e6f68)

# Step 2: Set Up the User Interface
  
Drag a label and two buttons to the sole View. Change the label's text to uniquely identify it. Further, change the text on both buttons to "Start" and "Stop" respectively. These buttons will be used to start and stop measurement:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/039d5136-28d3-4f59-b8d4-772404098aa8)
  
Be sure to add appropriate constraints as UI elements are added to the storyboard. The constraints used for this app will be provided in the accompanying screenshots:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/a97a4988-2932-440d-bcbd-4c26c5c72b46)
  
# Step 3: Connect Outlets and Implement Core Motion in ViewController Swift file

Be sure to connect the label and buttons that were added to the storyboard as outlets within the ViewController Swift file:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/49316dbb-1efa-4eea-abd5-61e72325ce07)
  
Further, connect the start and stop buttons as actions within the ViewController Swift file. These will be used to notify our code that measurement has started and stopped:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/8cd711eb-15cb-4e8c-9a29-6e44c772ba74)
  
Your ViewController.swift file should now look like:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/1c128498-48fd-4e15-b120-bc31839b9842)
  
Now it's time to implement the CoreMotion framework! This is as simple as adding  
```
import CoreMotion
```  
to the top of ViewController.swift. With the import statement added, classes like **CMPedometer** are now available. Go ahead and create a pedometer object which will be used later to extract distance walked:  
```
let pedometer = CMPedometer()
```  
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/a1cf1bd2-f2a6-44b7-a8bc-444ca60fd6b9)
  
Add a class variable to your ViewController.swift file called **endingLengthDistance** which will be used to store the distance walked.
```
var endingLengthDistance: Double = 0.0
```  
 Under the **startMeasurement** action function, set this variable to 0.0. We want this value reset if the user wants to recollect a certain measurement and press Start repeatedly. Also add the following code to the **startMeasurement** function:
```
pedometer.startUpdates(from: Date()) { pedometerData, error in }
```
**.startUpdates** is an instance method of the CMPedometer class which tells the pedometer object to start reporting data. **from:** is used to specify a date from which to start reporting data. This can be in the past to report historical walking data, but we'll be using **Date()** to collect walking data from the moment the Start button is pressed. Lastly, **{ pedometerData, error in...}** is a closure that will be executed when the pedometer provides new data or encounters an error during the update process:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/a3051375-1b66-45cc-9eac-5a1db6bbeb98)

Next, we'll add the following code within **.startUpdates**:
```
if let distanceData = pedometerData?.distance?.doubleValue {
    self.endingLengthDistance = distanceData
}
```
This conditional statement unwraps the optional **distance** property from the object **pedometerData**. Other properties can be accessed like the number of steps taken since updates began, but we only require the "distance" property for our purposes. The class variable **endingLengthDistance** is continuously updated with this distance data. Note, this distance is given in "meters" by default:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/6a933725-2000-4681-8d52-247a9dd9483c)
  
Next, go ahead and copy the following code into the **stopMeasurement** action function
```
self.pedometer.stopUpdates()
var endingDistance: Double
endingDistance = round(100 * self.endingLengthDistance) / 100
self.lengthOutputLabel.text = String(endingDistance) + " meters"
```
**self.pedometer.stopUpdates()** does exactly as it says and haults the reporting of walking data. This is called so that the most recent value before Stop was pressed is stored within **self.endingLengthDistance**:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/e4baa51e-e71d-402b-8620-9a893c788ad1)
  
It's now time to build the app and test the pedometer! The simulator included with Xcode is not able to report motion data. Thus, be sure to change the target build location to an iPhone connected to your iMac device.
