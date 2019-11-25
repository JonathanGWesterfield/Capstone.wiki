# Welcome to the Capstone wiki!

The code base is split apart into 3 distinct sections. First there is the Android Camera application that records the flight. This portion is written in Java and its specific code document is generated with Doxygen. The second portion of the code base is the OpenCV tools that analyze the footage sent back from the phones. Using OpenCV, both video files are analyzed to extract the coordinates of the drone from the videos in 2 separate Python processes. Lastly, the coordinates are  merged together to be displayed on the Flight App user interface. Both the OpenCV process and Flight App are documented using Sphinx.

# Links to Everything
 * [Android Camera Documentation](https://github.com/JonathanGWesterfield/Capstone/blob/master/docs/android-html/index.html)
 * [Flight-App Documentation](https://github.com/JonathanGWesterfield/Capstone/blob/master/docs/flight-app-html/index.html)
