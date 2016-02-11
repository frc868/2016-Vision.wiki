Welcome to the 2016-Vision wiki!

This project is designed to allow one to quickly create, test and adjust image processing filters based on OpenCV operations.

Specifically, this implementation is tailored to detecting various targets in the FRC Robotics competitions. 

Usage often consists of four steps:

1. [Image Processing](https://github.com/frc868/2016-Vision/wiki/Image-Processing)
   \- Using various predefined filters to remove background objects from the image
2. Polygon Detection  - Generating OpenCv Polygons, which consist of a collection of points in the image bound together
3. Polygon Processing - Removing polygons that are obviously too small/large etc then finding the 'best' polygon (the likely target)
4. Target Analysis    - Using information about the target (size, location on screen) to get information about the target (such as distance) then printing to the console, screen, or network tables (for use by a roboRIO)