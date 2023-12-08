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
  
Next, go ahead and copy the following code into the **stopMeasurement** action function. Notice that we are rounding the distances to two decimal places in order to reduce the mess of a raw value shown on the screen.
```
self.pedometer.stopUpdates()
var endingDistance: Double
endingDistance = round(100 * self.endingLengthDistance) / 100
self.lengthOutputLabel.text = String(endingDistance) + " meters"
```
**self.pedometer.stopUpdates()** does exactly as it says and haults the reporting of walking data. This is called so that the most recent value before Stop was pressed is stored within **self.endingLengthDistance**:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/e4baa51e-e71d-402b-8620-9a893c788ad1)

# Step 4: Performing the First Test
It's now time to build the app and test the pedometer!. The simulator included with Xcode is not able to report motion data. Be sure to follow these next steps carefully to ensure you are able to deploy to a physical iPhone device.  
  
  
Change the target build location to an iPhone connected to your iMac device:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/dd119382-743c-4816-9df1-39ce9b7f1782)

Sign into Xcode with an valid Apple ID and select the Apple ID account as the "Team" under "Signing & Capabilities" in the project settings:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/97e9d5f5-49cc-4ecb-af97-d871da40170d)
  
Attempting to build the app now will result in an error similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/d1ada201-c48a-40af-9337-f77472151391)
  
Thankfully Apple has a safeguard in place to prevent applications from collecting certain sensor data without consent. In order to give the app consent to use motion-related data, two additional steps are required.

**1)** Navigate to the Info.plist file within the file navigator panel:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/0d42a776-6d35-4189-b021-8b6ebcbb08c0)
  
Add a new key and value pair. The key name is "NSMotionUsageDescription":
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/98d92174-383d-4687-a074-602cb0135350)
   
The value is a string whose contents can be determined by the developer. For our app, copy and paste the following string for the value, "This app needs to be able to access your motion use":
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/4ea9cf1e-847b-4843-87a8-73088c43d672)
  
**2)** On your iPhone device, navigate to "VPN and Device Management" under General settings:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/4718d7f2-e178-4a8c-81bf-ca5ddce94dec)
  
Click on the cell titled "Developer App":
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/71d940c8-187e-4acb-9636-b1fdd045b98e)
  
Make sure the "RoomMeasure" app is verified. If it's not, click "Verify" to add it as a verified app. **Without these steps, neither the pedometer data can be accessed nor will the app launch.**
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/87ac024d-e7d4-4582-9d14-67aa44829175)
  
Now, build the app to your device and it will automatically launch once installed. On the very first launch, there will be an alert similar to the following where you will give consent to the use of your motion data:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/005fa08f-a0e8-4d79-99df-efcc5b8defa5)
  
Your app should now look similar to the following:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/32129cf0-53b1-4cb3-9e95-532460f30456)

You can now test the app! Begin by pressing Start, placing your iPhone device in your pocket, and walking the length of a room in your home. Once you've reached the end of the room, retrieve your iPhone from your pocket and press Stop to display the distance traveled:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/cc6a0f08-4dd6-4ec1-8d9a-2957cb40443d)

With some fairly simple code we were able to utilize the pedometer data. This prevents us from having to create our own algorithms or processes for converting sensor data into discrete steps. Now, let's improve the app by allowing the user to discern between and collect a length distance, a width distance, and a height distance.

# Step 5: Using CMAltimeter and Improving the App

We'll begin by reworking our current UI. Introduce a Segmented Control UI object to the View. Increase the number of Segments in the attribute panel to 3 and label segments 0, 1, and 2 "Length", "Width", and "Height" respectively:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/f9a24fe0-cfcf-4b08-a2bf-4ef99f91787e)
  
Delete the existing label and introduce 6 new labels to the View. 3 of these will be used to display the collected measurements. Go ahead and rename them  "lengthOutputLabel", "widthOutputLabel", and "heightOutputLabel" and remove the default text displayed. The other 3 labels will be used to identify which measurement we just collected. Go ahead and change their default text displayed to "Length:", "Width:", and "Height". Embed the 3 output labels in a vertical stack view, embed the 3 measurement labels in another vertical stack view, and combine both vertical stack views into a horizontal stack view:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/75707c57-c52a-446c-95cd-14674bb77f87)
  
Remember to add constraints as necessary to resolve errors and ensure UI components display properly:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/d8d37c44-bfe2-451d-96a1-de4325f85642)

Add outlets for the 3 output labels AND the Segment Control UI object to the ViewController.swift file:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/4611b6e3-59ae-431c-8358-8635ac082c6b)
  
Now switch to the ViewController.swift file in the file navigator pane and add two additional class variables to join the existing **endingLengthDistance** variable. Declare them as a Double and set their initial values to 0.0. These will be used to store the distances collected for room length, width, and height:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/23ba088a-267d-45fb-bd4f-b8df2906394b)
  
Find the **startMeasurement** action function and create a switch statement with 3 cases for each of the 3 distances we're measuring. The switch statement checks the value of **dimSegment.selectedSegmentIndex**. This value represents the currently selected segment, either 0, 1, or 2. This will allow us to use the same Start and Stop buttons for each type of measurement. You can insert the following code to accomplish this:
```
switch dimSegment.selectedSegmentIndex {
        case 0:
            
            self.endingLengthDistance = 0.0
            pedometer.startUpdates(from: Date()) { pedometerData, error in
                if let distanceData = pedometerData?.distance?.doubleValue {
                    self.endingLengthDistance = distanceData
                }
            }
        case 1:
            
            self.endingWidthDistance = 0.0
            pedometer.startUpdates(from: Date()) { pedometerData, error in
                if let distanceData = pedometerData?.distance?.doubleValue {
                    self.endingWidthDistance = distanceData
                }
            }
        case 2:
       
            self.endingHeightDistance = 0.0
            altimeter.startRelativeAltitudeUpdates(to: OperationQueue.main) { (data, error) in
                if let altimeterData = data?.relativeAltitude.doubleValue {
                    self.endingHeightDistance = altimeterData
                }
            }
            
        default:
            break
        }
    }
```
The code for measuring "Width" is essentially duplicated from the code that measures "Length":
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/9a8843b6-ca8c-419c-936b-d768eabadd80)
  
Notice that we still lack code for the third case which represents the height of the room we want to measure. This is where we introduce another facet of the CoreMotion framework, CMAltimeter. CMAltimeter is similar to CMPedometer in that it's a class within the CoreMotion framework that allows for the collection of sensor data. This time it's altitude data from the altimeter:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/32bd895c-d61e-426b-bcd4-e764d5e06ed7)

Now, add the following code to the third switch case within the **startMeasurement** action function to enable the collection of altimeter data
```
self.endingHeightDistance = 0.0
            altimeter.startRelativeAltitudeUpdates(to: OperationQueue.main) { (data, error) in
                if let altimeterData = data?.relativeAltitude.doubleValue {
                    self.endingHeightDistance = altimeterData
                    print(self.endingHeightDistance)
                }
            }
```
The line ```print(self.endingHeightDistance)``` can be used to observe the active reporting of altimeter data within the Xcode console. Notice the code ```altimeter.startRelativeAltitudeUpdates(to: OperationQueue.main) { (data, error) in...}```. Similar to ```pedometer.startUpdates```, this tells the sensor to begin reporting altitude data and to store that data within the **data** variable. The updates are routed through the main operation queue, which is typically used for updating the user interface. **self.endingHeightDistance** is continuously updated with the most current relative altitude. "Relative altitude" is a measure of the relative change in altitude since data reporting began. This contrasts against "Absolute altitude" which is a measure of the altitude in relation to sea-level:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/18a3011e-a014-4333-86bd-2bf80a7cd1b9)
  
Now, in the **stopMeasurement** action function, complete the other switch cases using the following code
```
switch dimSegment.selectedSegmentIndex {
        case 0:
            pedometer.stopUpdates()
            
            var endingLengthDistance: Double
            if self.distanceUnitsString == "Meters" {
                endingLengthDistance = round(100 * self.endingLengthDistance) / 100
            } else {
                endingLengthDistance = round(100 * self.endingLengthDistance * 3.28084) / 100
            }
           
            self.lengthOutputLabel.text = String(endingLengthDistance) + " " + self.distanceUnitsString.lowercased()
            self.lengthCubeLabel.text = String(endingLengthDistance)
            
        case 1:
            pedometer.stopUpdates()
            
            var endingWidthDistance: Double
            if self.distanceUnitsString == "Meters" {
                endingWidthDistance = round(100 * self.endingWidthDistance) / 100
            } else {
                endingWidthDistance = round(100 * self.endingWidthDistance * 3.28084) / 100
            }
            self.widthOutputLabel.text = String(endingWidthDistance) + " " + self.distanceUnitsString.lowercased()
            self.widthCubeLabel.text = String(endingWidthDistance)
            
        case 2:
            altimeter.stopRelativeAltitudeUpdates()
            
            var endingHeight: Double
            if self.distanceUnitsString == "Meters" {
                endingHeight = round(100 * self.endingHeightDistance) / 100
            } else {
                endingHeight = round(100 * self.endingHeightDistance * 3.28084) / 100
            }
            self.heightOutputLabel.text = String(endingHeight) + " " + self.distanceUnitsString.lowercased()
            self.heightCubeLabel.text = String(endingHeight)
            
        default:
            break
        }
```
Similar to **pedometer.stopUpdates**, we again need to call **altimeter.stopRelativeAltitudeUpdates** so that our class variable **self.endingHeightDistance** has the most recent relative altitude reported. Relative altitude is also given in meters by default and is rounded to reduce the messiness of the output:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/bcafbc93-809c-4de9-b2a8-cdbe1e7047ed)

Now, build and run the app again. You should find the open looks similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/8e6bcc5c-d03b-4923-a0e2-0b7072a74bd8)
  
We're now able to measure both length and width of a room using the pedometer data and display them as distinct measurements:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/09663335-6b86-4c5c-bce2-b20651bd1765)
  
To measure a room's height, select the "Height" segment. Place your iPhone device flat on the floor and press Start. Raise your iPhone device to the ceiling of you room (perhaps stand on a stable chair) and hold it flat against the ceiling for a couple seconds. Press Stop with the phone still raised to the ceiling. We are now able to collect all three dimensions and effectively allow the user to calculate the surface area of the floor or walls or simply collect the raw distances to be used however they need:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/f84ed8f6-741c-4b05-ba93-da1222645e96)
  
# Step 6: Changing Displayed Units
Now we'll improve the functionality of the app before calling this demo complete. We will add a second screen which will allow us to change the units of the measurements from meters to feet.
  
Go ahead and add a new "View Controller" UI object to your storyboard, as well as a "Navigation Controller" object.
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/c7170bff-f0f2-4394-84c7-a6552e54ad2e)
  
Delete the "Root View Controller" that is currently attached to the Navigation Controller. Click and drag the "Storyboard Entry Point" away from its current ViewController (where all our work is currently located) and attach it to the Navigation Controller:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/5069da98-1b3b-418f-bda5-bdf24bf27cb4)
  
Now CTRL-click and drag from the Navigation Controller to the ViewController with all our current work and apply the relationship segue "root view controller". This keeps the ViewController as the starting point of the app while allowing us to introduce navigation to other screens:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/ca0a13ba-99dc-4665-9558-69b5b8147ee2)
  
Your storyboard should now look similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/0dbf1a18-60be-4aa6-8c7e-3c7d94e208cb)
  
Introduce a "Bar Button Item" UI component and drag it to the upper-right corner of the ViewController to introduce a Navigation Controller bar button. This will be used to navigate to the screen where we will change the units:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/dfdbfe00-86d3-40f8-8ca3-b1cf191ae36b)

Change the displayed text of the bar button item via the attribute panel to "Change Units". CTRL-click and drag from the bar button to the empty spare View Controller we created earlier to introduce a "Show" segue. Make sure to fill in a unique identifier in the attributes panel like "changeUnitsSegue". This will be used later when we introduce a delegate:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/78b5403f-4638-4914-bf0c-fcdbf3ba5845)
  
After the segue has been attached, a navigation bar button will be added to the once empty spare View Controller called "< Back". Go ahead and add ANOTHER navigation bar item to the upper-right corner of the empty View Controller and change its displayed text to "Save". This will be used to save the selected units and return us to the main measurement screen:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/25d37efa-ffb3-4688-9350-4f0419e58b99)
  
Introduce two labels to the empty View Controller and change their displayed text to "Choose Units" and "Meters" respectively. Embed them in a horizontal stack view:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/7a893505-6e43-4535-8d75-a574645b88e1)
  
Next, introduce a picker UI object. Again, be sure to add constraints where appropriate and to avoid UI conflicts. This picker will contain the list of units that can be selected from:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/4c2c3038-5854-44df-812c-32fb0f1ab457)
  
Create a new project file. Make it a Cocoa Touch Class and name it "ChangeUnitsViewController". Make sure it is a subclass of UIViewController:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/a1b369df-06ec-4874-89ce-e3997f35dd6c)
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/28e9a855-a276-4378-8e5a-68654974f43b)
  
In the storyboard, be sure to change the Class of the view controller with the unit picker to this new "ChangeUnitsViewController" in the attributes panel:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/48974ffa-c504-48f9-a08e-dd629df065be)
  
Open ChangeUnitsViewController.swift in the file navigator panel and create outlets for the "Save" button, the "Meters" label, and the picker. Create an action function for the "Save" button. This will be used later to return to the measurement screen with our new units:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/69cb7878-909e-4c00-9e74-059066914f4c)
  
Since we introduced a picker we have to define its DataSource and Delegate functions. Use the following code and place it at the bottom of your ChangeUnitsViewController.swift file outside of the class definition:
```
extension ChangeUnitsViewController : UIPickerViewDataSource, UIPickerViewDelegate {
    
    func numberOfComponents(in: UIPickerView) -> Int {
        return 1
    }
    
    func pickerView(_ pickerView: UIPickerView, numberOfRowsInComponent component: Int) -> Int {
        return self.pickerDistData.count
    }
    
    func pickerView(_ pickerView: UIPickerView, titleForRow row: Int, forComponent component: Int) -> String? {
        return self.pickerDistData[row]
    }
    
    func pickerView(_ pickerView: UIPickerView, didSelectRow row: Int, inComponent component: Int) {
        selectionDist = self.pickerDistData[row]
        distanceUnitsLabel.text = self.pickerDistData[row]
    }
}
```
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/305a9f2b-c2de-41ea-a443-8e61038488bc)
  
Declare a function for the delegate that will be defined later in the ViewController.swift main measurement file. Also, add the following class variables to ChangeUnitsViewController.swift
```
var pickerDistData: [String] = [String]()
    let dataForDistPicker = ["Meters", "Feet"]
    var selectionDist: String = "Meters"
    var delegate: ChangeUnitsViewControllerDelegate?
```

And lastly add the following code to the action function we created earlier for the save button:
```
if let d = self.delegate {
            d.unitsChanged(distanceUnits: selectionDist)
        }
        navigationController?.popViewController(animated: true)
```
Your code should now look similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/8ec69408-a702-4cd8-870e-6ef196589f50)
  
Add the following code to **viewDidLoad()**. This code will set the picker delegate, picker data source, enable selection of units in the picker. There are other helpful things in this code like tap gestures to allow the user to present the picker once the "Meters" label is tapped or hide the picker once a selection is made:
```
self.pickerDistData = dataForDistPicker
        self.pickerDist.delegate = self
        self.pickerDist.dataSource = self
        
        if let index = self.pickerDistData.firstIndex(of: self.selectionDist) {
            self.pickerDist.selectRow(index, inComponent: 0, animated: true)
        } else {
            self.pickerDist.selectRow(0, inComponent: 0, animated:true)
        }
        
        self.pickerDist.isHidden = true
        
        let tapGesture = UITapGestureRecognizer(target: self, action: #selector(distanceUnitsLabelTapped))
        self.distanceUnitsLabel.addGestureRecognizer(tapGesture)
        
        self.distanceUnitsLabel.isUserInteractionEnabled = true
        
        let tap = UITapGestureRecognizer(target: self, action: #selector(ChangeUnitsViewController.dismissPicker))
        
        view.addGestureRecognizer(tap)
        
        distanceUnitsLabel.text = self.selectionDist
```
Add the following code just outside of **viewDidLoad()** to enable the tap gestures that show and hide the picker:
```
@objc func dismissPicker() {
        self.pickerDist.isHidden = true
    }
    
    @objc func distanceUnitsLabelTapped() {
        self.pickerDist.isHidden = false
    }
```
Your ChangeUnitsViewController.swift file should now look similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/f0dc2b02-6d96-4acd-874c-b0349833efde)
   
Finally, return to ViewController.swift and copy and paste the following code anywhere within the class. This allows the "Meters" or "Feet" string to be passed between the two views via a delegate:
```
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == "changeUnitsSegue" {
            if let dest = segue.destination as? ChangeUnitsViewController {
                dest.delegate = self
                dest.selectionDist = self.distanceUnitsString
            }
        }
    }
```
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/3e0192d2-d15f-4519-a5d4-a051ebae7925)

After building and running the app, a user can now press "Choose Units" to navigate to our new screen. If the "Meters" label is tapped, the picker shows and "Feet" can be selected. Pressing "Save" returns the user to the main measurement screen where any currently displayed measurements are updated to the new units:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/ecbcdedd-ad6c-433a-a48b-86886d6d6d92)
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/0cc4b3b7-854b-422f-89dc-479f74526044)
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/9be24cc1-aa31-484a-b6c7-c4061ee146be)

# Step 7: Create a "model" Room and Final Touches

The final major improvement to the RoomMeasure app will be a cube icon which represents a user's room. The collected measurements will be displayed next to the cube to give visual feedback to the user.

Return to the storyboard and search within the Symbols library for "cube":
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/09de2d6e-f1f2-496c-b067-23a82170eb30)
  
Drag it to the main measurement screen and add these recommended constraints:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/0cbd8ed8-b03a-45cb-bffa-e46d20ad3c21)
  
Create 3 new labels and add them to the measurement screen. The following constraints are recommended but may need adjustment if the text ends up colliding with the cube. As you constrain each label to the cube, be sure to change the displayed text of each label to "length", "width", and "height" to keep track. These labels will soon be rotated programmatically and we will need to discern between them:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/b82c6f23-cbc3-4173-b2c0-736e3c5d546a)
  
Add the 3 labels as outlets to the ViewController.swift file:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/74e03aa9-a963-47e7-939f-cdd0eae8da44)

Add the following code to the ViewController.swift's **viewDidLoad()** function:
```
self.lengthCubeLabel.transform = CGAffineTransform(rotationAngle: CGFloat.pi / 6)

self.widthCubeLabel.transform = CGAffineTransform(rotationAngle: CGFloat.pi / -6)
        
self.heightCubeLabel.transform = CGAffineTransform(rotationAngle: CGFloat.pi / -2)
```
This will align the labels to the angles of the cube and visually identify each measurement with a different side-length of the cube:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/d202d5d0-3194-460e-ba27-790119b36c10)
  
Lastly, in order to update these labels as measurements are collected (or units are changed), add each line of code to each respective switch case BOTH in the **stopMeasurement** action function AND the **unitsChanged** delegate function:
```
self.lengthCubeLabel.text = String(endingLengthDistance)
self.widthCubeLabel.text = String(endingWidthDistance)
self.heightCubeLabel.text = String(endingHeight)
```
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/bca26510-b8eb-4aeb-99e8-910fb057263e)
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/545de0b2-58b9-4b63-a533-1eb4d3f62c04)


One optional addition is the use of alerts to present the user with instructions. The following code can be placed inside each case of the switch statement within the **startMeasurement** action function:
```
let alertStart = UIAlertController(title: "", message: "Put phone in pocket and begin walking", preferredStyle: .alert)
            self.present(alertStart, animated: true, completion: nil)
            Timer.scheduledTimer(withTimeInterval: 3.0, repeats: false, block: {_ in
                alertStart.dismiss(animated: true, completion: nil)
            })

let alertStart = UIAlertController(title: "", message: "Put phone in pocket and begin walking", preferredStyle: .alert)
            self.present(alertStart, animated: true, completion: nil)
            Timer.scheduledTimer(withTimeInterval: 3.0, repeats: false, block: {_ in
                alertStart.dismiss(animated: true, completion: nil)
            })

let alertStart = UIAlertController(title: "", message: "Lift phone to desired height", preferredStyle: .alert)
            self.present(alertStart, animated: true, completion: nil)
            Timer.scheduledTimer(withTimeInterval: 3.0, repeats: false, block: {_ in
                alertStart.dismiss(animated: true, completion: nil)
            })
```
And your ViewController.swift file's **startMeasurement** function should look similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/7bc7326f-1534-4c23-91c9-22bf10a999f6)
  
# Step 8: The Completed RoomMeasure Demo App

Run and build your app to your iPhone device and start collecting measurements! Your app should now look similar to:
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/f7e69406-72f8-4566-b2e3-991d1ee90e97)
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/c189a157-23f1-4ebe-8b26-1a997139c14c)

Feel free to add your own touches like custom colors!
![image](https://github.com/dgidus/RoomMeasureApp/assets/89928300/0085207f-0463-4002-904c-7c0b5494a997)

