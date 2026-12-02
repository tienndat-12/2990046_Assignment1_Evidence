### Please push the robot forward for several times to ensure the target_encoder_count will never falls below negative -> LIMITATION of the controller

### Serial-Controlled Motion Activation - Arduino source code ("Indi_D" in "2990046_Arduino_Code.zip")

Controls the execution of the gyroscope monitoring and encoder-based rotation routine through serial commands.
To obtain the serial report data:
- Tools -> Board -> M5StampC3
- Tools -> Port -> 'check device manager"
- Tools -> USB CDC On Boot -> Disable 
- Tools -> Upload Speed -> 115200

The controller is located in "Controller.cpp" file

**Operation:**
- "enable = 0": Disables the motion-control routine.
- "enable = 1": Activates gyroscope data acquisition and rotational movement.
- "Serial command 2": Enables the motion routine.
- "Serial command 1": Disables the motion routine.

**Execution sequence:**
1. Check the current enable state.
2. If enabled, execute "reportGyroscope()" to acquire and transmit IMU measurements.
3. Execute "Rotate()" to perform the predefined anticlockwise rotation using encoder feedback.
4. Continuously monitor serial input for activation or deactivation commands.

**Functions involved:**
- "reportGyroscope(robot, imu, server, now)"
- "Rotate(robot, now, 230, 230)"

**Serial Commands:**
"1": Disable motion control
"2":Enable motion control

**the current code is for anticlockwise rotation

For rotation direction changes:
 "Robot(...)" function -> (884 -> 889) swap accordingly -> (894 -> 918) swap accordingly as well. 
"PIDcontroller(...) -> (lines 520 and 521) swap accordingly -> (544->550) swap accordingly

**Note:** The rotation is encoder-controlled, while the gyroscope is used for measurement and data logging. The robot should be connected to PC through cable connection. 


### Data Collection - CSV processing ("2990046_Dat_Tran_Gyroscope.csv")
hit copy in serial monitor in arduino -> use import wizard to paste in the csv file following the provided order.


### Data analysis - Jypyter notebook("2990046_gyroscope_heading_analysis.ipynb")
Change the file name accordingly in section 1.
Figure 1 in the report is located at section 15.
Figure 2 is the last section in the notebook.

3 saved pdf file has been downloaded for the results in the report. 
