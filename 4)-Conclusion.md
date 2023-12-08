# In Summary

The original idea for this demo app was to use accelerometer data directly to allow a user to lift their phone and measure their own height. Since position is the double integral of acceleration, integration was going to be used to convert acceleration into a distance traveled. Through extensive research, I ultimately came to the understanding that any given iPhone's accelerometer is not precise enough to double integrate acceleration into position without a severe amount of accumulating error.
  
See the following Stack Overflow links where this topic has been brought up and shot down many times over:  
[Here](https://electronics.stackexchange.com/questions/156192/accelerometer-double-integration-error)  
[Here](https://stackoverflow.com/questions/32401446/position-estimation-for-ios-using-accelerometer)  
[and Here](https://stackoverflow.com/questions/7829097/android-accelerometer-accuracy-inertial-navigation/7835988#7835988)  
[and also Here](https://stackoverflow.com/questions/4056973/accelerometer-to-relative-position?rq=3)  
  
Using extracted pedometer data was the most accurate use of the CoreMotion framework to calculate distance traveled by the a device horizontally I could find, and altimeter data the most accurate vertically. Raw accelerometer data is too "noisy" to make any accurate measurements of distance (this can be seen being discussed in the aforementioned stackoverflow posts). However, the proprietary process used by Apple to collect data from several sensors and abstract it into steps is far more accurate than double-integrating acceleration. In general, pedometer data is not incredibly accurate due to "the possibility of underestimation due to noncarrying time" found researchers [who studied the accuracy of the iPhone's pedometer](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6329418/). This problem is avoided through the explicit instruction that length and width require the device to be placed in one's pocket and later retrieved.  
  
Other avenues a developer could pursue is the CoreLocation framework and CLLocationManager class. Perhaps this framework could be used to verify the accuracy of the pedometer data collected. It cannot, however, be used to measure vertical distances.
  
The CoreMotion framework allows a developer to utilize incredibly useful sensor information that are constantly measuring complex physical phenomena. Acceleration, barometric pressure, angular velocity, relative rotation, and more are always available!

Find the complete source code: [here](https://github.com/dgidus/RoomMeasureApp)