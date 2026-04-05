💾 Build & Installation
Step 1: Install the Arduino IDE
Download Arduino IDE from arduino.cc
Install and launch the application
Step 2: Add ESP32 Board Support
Open Arduino IDE
Go to: File→Preferences
In Additional Board Manager URLs , paste:
https://dl.espressif.com/dl/package_esp32_index.json
Click OK
Go to: Tools→ Board→Board Manager
Search for "ESP32" and install the latest version
Step 3: Install Libraries
Option A: Manual Installation (Recommended)
Copy the lib/ESP32Servofolder to your Arduino libraries directory:

Windows :C:\Users\<YourUsername>\Documents\Arduino\libraries\
macOS :~/Documents/Arduino/libraries/
Linux :~/Arduino/libraries/
Copy the lib/WiFifolder to the same libraries directory

Restart Arduino IDE

Option B: Installation via Arduino Library Manager
Open Arduino IDE
Go to: Sketch→ Include Library→Manage Libraries
Search for "ESP32Servo" and click Install
The WiFi library is built-in to the ESP32 core
Step 4: Configure Board Settings
Go to: Tools→ Board→ select “ESP32 Dev Module” (or your specific ESP32 variant)
Select the appropriate COM Port under Tools→Port
Configure settings:
Upload Speed : 115200
Flash Frequency : 80 MHz
Flash Mode : DIO
Step 5: Upload Code
OpenRoboticArm.ino
Click the Upload button (→ icon)
Wait for compilation and upload to complete
Open the Serial Monitor ( Tools→ Serial Monitor) to view status messages
