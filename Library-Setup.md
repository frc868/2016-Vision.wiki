# Introduction

This page details how to configure OpenCv and this project to run on your computer.

## Windows

First, you must install the [OpenCv Library](http://opencv.org/downloads.html). Currently we use **Version 2.4.11**.

Second, set the install location of the library in your %PATH%:

Find **Advanced System Settings** from your **System settings**. This brings up the **System Properties** page to the **Advanced** tab. From there, you need to select the **Environment Variables** button and add (or edit if it exists) a PATH variable to the User Variables list. Set the value of PATH to something like the following (you will need to change the directory based on where you installed OpenCV):

    %PATH%;C:\Users\YOUR_LOGIN\java-libs\opencv\build\x64\vc12\bin

## Eclipse

To run under Eclipse, you will need to define a User Library named OpenCV-2 and add the OpenCV JAR file to it (the native OpenCV libraries also need to be available). Adding the OpenCv sources is necessary, and adding the javadocs is very useful and highly recommended.

1. Right Click on the project you would like to add OpenCV to the project
2. Select Build Path > Add Libraries
3. Select User Library and click Next
4. Select User Libraries on the right
5. Select New on the right
6. Enter `OpenCV-2.4.11` as the Library Name
7. Click Add External JARs
8. 

## NetBeans

To run under NetBeans, you need to define an OpenCv library.
