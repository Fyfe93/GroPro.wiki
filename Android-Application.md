# Overview
To provide user control over specific parameters and settings that are of the user's preference, it is necessary to include 
an external application that configures the system appropriately. The application communicates with the Raspberry Pi over a 
local network, manually overriding the system when the user creates parameter changes. Currently the parameters that can be 
set by the user are; Visible LED brightness, UV LED brightness, IR LED brightness and period of sleep. The application is required to respond in realtime to the users interactions, with the PI implementing these instructions at a similar rate. The GUI should operate at a refresh rate of between 24-60fps, which is the Android application standard of operation.    

# Development
The Android app is developed using the QT framework in order to allow cross compatibility between mobile operating systems and high level access to the networking protocols. The particular protocol used for this system is a Transmission Controlled Protocol, server-client based.