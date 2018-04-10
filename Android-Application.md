# Overview
To provide user control over specific parameters and settings that are of the user's preference, it is necessary to include 
an external application that configures the system appropriately. This may be required if the user wants to mix the brightness levels to produce a more optimum ratio or configure the wavelengths for nurturing their plant. The application communicates with the Raspberry Pi over a 
local network, manually overriding the PID control when the user creates parameter changes. Currently the parameters that can be set by the user are; Visible LED brightness, UV LED brightness, IR LED brightness and colour temperature. The application responds in realtime to the users interactions, with the PI implementing these instructions at a similar rate. The GUI operates at a refresh rate of between 24-60fps, which is the Android application standard of operation. The widgets are arranged to clearly indicate the automateable parameters to the user. The application also comes with a bright and vibrant colour scheme and slick user experience. 

# Development

## Processing
The Android app is developed using the QT framework in order to allow cross compatibility between mobile operating systems and high level access to the networking protocols. The particular protocol used for this system is a Transmission Controlled Protocol (TCP), and is server-client based. The QT framework is written in C++ which allows for a low level approach to developing mobile applications. The traditional approach to mobile application development is to use the Android Studio IDE or XCode and develop using Java or Swift but this limits the application to either being developed for Android or IOS and is not cross platform. QT being a cross-platform framework rectifies this issue and allows for development using one language.
The high level networking API provided by QT uses signal and slot methods to intuitively pass around data.

## Graphical User Interface
The graphical user interface was created using QT Creator and is contained within a QML file for the project. QML is a mark-up language for QT that makes it easy to compose a Graphical User Interface for your application. This can then be accessed from the C++ main file to communicate between front-end and back-end elements in the application. In this case it is used to send slider and button events through the TCP network connection to the server. The Slider and Button widgets were positioned using the QT Creator editor and their parameter limitations set inside the QML file. The finished GUI is shown below:

<p></p><p> <img src="https://github.com/Fyfe93/GroPro/blob/master/Images/GroProGui.png" alt="GroProControllerGui" width="360"/> </p>