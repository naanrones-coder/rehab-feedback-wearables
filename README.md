Low-cost wearable prototypes that explore one problem: helping patients recovering from stroke and similar conditions do their physiotherapy exercises correctly at home.
Status: learning prototypes. They are not medical devices and have not been clinically validated or tested on patients.
The problem:
Patients recovering from stroke and similar conditions are often prescribed physiotherapy several times a week. Travel distance and cost cause many visits to drop off, and recovery can plateau because nobody can tell whether the home exercises are being done correctly.
What it does:
Measures joint bend with a flex sensor and movement and orientation with an MPU6050
Compares movement with a calibrated target range
Gives instant LED and buzzer feedback during each repetition
Logs session data on the device so a physiotherapist can review it periodically
Hardware: [microcontroller, e.g. Arduino Nano / ESP32], flex sensor, MPU6050, LEDs, buzzer, [storage, e.g. SD card module / EEPROM], [battery and charging module]
Software: Arduino sketch, and a browser application built with HTML, CSS, JavaScript, and the Web Serial API
How it works:
The Arduino reads the MPU6050, calculates X-axis and Y-axis tilt angles, and sends them over serial at 115200 baud as comma-separated values, for example 12.45,-8.32.
The browser app connects to the Arduino with the Web Serial API and shows the live X and Y values.
Therapist mode: the therapist starts a recording, performs the wrist movement, and stops. The movement is stored as a reference profile.
Patient mode: the patient starts a session and repeats the movement. The app compares it with the reference, sample by sample.
Deviation is calculated as: Deviation = sqrt((Patient X - Reference X)^2 + (Patient Y - Reference Y)^2)
A prototype similarity score is calculated from the deviation. (Add the exact formula you used.)
Feedback: green means close to the reference, yellow means moderate deviation, and red means large deviation. A facial character reacts during the exercise. (Add your threshold values here.)
Separate graphs show therapist and patient movement for the X axis and the Y axis.
The session can be exported as a CSV file.
CSV columns: sample number, therapist X, therapist Y, patient X, patient Y, deviation, similarity score
Wiring (Arduino Uno to MPU6050): VCC to 5V, GND to GND, SDA to A4, SCL to A5. (Check your module's labels and voltage rating.)
Open the Arduino sketch in the Arduino IDE, select your board and port, and upload it.
Close the Arduino Serial Monitor. Only one program can use the serial port at a time.
Open the app (index.html) in Google Chrome or Microsoft Edge. The Web Serial API does not work in Firefox or Safari.
Click Connect, choose the Arduino's port, and check that the X and Y values update.
Record a reference in therapist mode, then switch to patient mode and perform the same movement.
Results:
Add real numbers from your testing before sharing widely, for example:
Tested with [N] consenting healthy volunteers on [exercise name]
[How well the deviation score separated correct and deliberately wrong movements]
[Angle error compared with a reference such as a protractor or goniometer]
[Anything else you measured, such as battery life for Prototype 1]
Results graph:
Limitations:
Tested only on healthy volunteers (or not yet tested; update this line), never on patients
Tilt angles come from the accelerometer, which gets noisy during fast movement. Combining it with the gyroscope would improve this.Compares samples at the same time positions, so a patient who moves correctly but more slowly than the therapist can score badly
Feedback thresholds were set manually and have not been tuned against clinical judgement
Needs calibration for each user and exercise
Not clinically validated and not approved for medical use
Future work:
Combine the strengths of both designs: wireless communication (ESP32 or Bluetooth), flex sensor and EMG sensing, and therapist review in one system
Improve movement alignment (time normalisation or dynamic time warping)
Add movement smoothness and jerk measures, session-based progress tracking, and therapist reports
Adaptive game difficulty
A pilot usability study with physiotherapist guidance
Safety and data:
These prototypes are for learning and demonstration. They must not be used to diagnose or treat anyone, or to replace professional physiotherapy. All test data comes from consenting volunteers and contains no personal identifying information.
