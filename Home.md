**Welcome to the Spotafinder-CSCI152-Project wiki!**

**Functional Requirements:**

<p>F1: Book Study Rooms </p>
<p>F2: Control Rooms (Lights and Temperature) </p>
<p>F3: Messaging - contact person who booked a room </p>
<p>F4: Levels of peak congestion/temp/noise through machine learning </p>
<p>Addons: </p>
<p>F5: friends list/contact list </p>
<p>F6: Congestion tracker heat map </p>
<p>F7: Room selection screen </p>
<p>F8: Newsfeed </p>

<b>Non-functional Requirements: </b>
<p>NF1: User data is hashed and kept safe </p>
<p>NF2: Data collected is sanitized and able to be used to train machine learning algorithms </p>
<p>NF3: Pricing of hardware is minimal </p>
<p>NF4: Hardware is easily portable and discreet</p>

<b>Hardware </b>
raspberry pi- Monitor congestion level, the brain of the operation
-Ask how many devices a person has on them
Particle xenon (Micro Contro)- Monitoring temp, humidity, sound level
-Sensors: SHT15 for temp and humidity and mic for sound level
Add-ons:
Actuators- controlling lights temp, etc.

<b>Platforms </b>
Google Cloud Platform
-Machine Learning and data analytics
Firebase
-Data organization and storage