The final sketch that puts everything together is called yuntrashsensor.ino and can be found here:
_https://github.com/InitialState/arduinotrashsensor/blob/master/yuntrashsensor.ino_

> _If you are uploading over WiFi use this version of the sketch that prints with Console instead: https://github.com/InitialState/arduinotrashsensor/blob/master/yuntrashsensor_console.ino_

**Make sure to replace Your_Access_Key on line 21 with your specific access key.**

Everything that you might need to change can be found in lines 7-31:

```arduino
// Initialize Ultrasonic Ranger pin
Ultrasonic ultrasonic(7);
// Distance to trash before you send a text alert
const int dist = 4;

////////////////////////////
// Initial State Streamer //
////////////////////////////

// URL to IS Bucket API
String ISBucketURL = "https://groker.initialstate.com/api/buckets";
// URL to IS Event API
String ISEventURL = "https://groker.initialstate.com/api/events";
// Access key (the one you find in your account settings):
String accessKey = "Your_Access_Key_Here";
// Bucket key (hidden reference to your bucket that allows appending):
String bucketKey = "yun_trash";
// Bucket name (name your data will be associated with in Initial State):
String bucketName = ":put_litter_in_its_place: Trash Sensor";
// How many signals are in your stream? You can have as few or as many as you want
const int NUM_SIGNALS = 2;
// What are the names of your signals (i.e. "Temperature", "Humidity", etc.)
String signalName[NUM_SIGNALS] = {"Dist (in)", "Empty trash?"};
// This array is to store our signal data later
String signalData[NUM_SIGNALS];
```

If you're not using Digital Pin 7, be sure to change it to whichever pin on the Yun you are using. You can also specify how full you want your trash to get before indicating that it needs to be taken out.

In the Initial State Streamer section the only thing you immediately need to change is accessKey. If you want to stream more or less information or change signal names/emojis, you can set that here too.

Before we run the sketch, let's go through what it is going to do.
* At the beginning of the sketch we are going to create a data bucket for our event streams. We will see "Posting Bucket!" printed to the serial monitor.
* The sketch will wait 2 seconds and take the range. It will then post that data. It should post twice rapidly in the beginning before waiting 15 minutes between measurements.
* Each event stream will be posted one at a time (because of length cap issues over WiFi). You will see "Sending event stream #" followed by the event stream number and data printed to the serial monitor.
* A new batch of 2 events will be sent every 15 minutes to your Initial State account

> Note: For initial testing purposes you may want to decrease the delay interval from 894000 to something more like 2-3000 on line 75

Upload the sketch to start your stream!

[<< Part 4: Initial State](Part-4.-Initial-State) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)