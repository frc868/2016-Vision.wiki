# Introduction

This wiki page will outline the basics of image processing via filters in OpenCv.

## Crop

This filter allows you to create a new image out of a subsection of the original image. If you know the target will be in a certain area, this can be very useful as it reduces the processor workload for other filters while ignoring obviously incorrect objects.

## Blur

This filter essentially smooths the image out (similar to anti-aliasing), which can allow for more consistent and smooth polygon detection. The issue is that it is _very_ processor intensive, and we have found it is more effective to adjust the actual camera's focus lens to get a blurred image.

## Color Space

This filter allows you to convert an image from the camera's BGR/RGB color space to one such as HSV/HSL. These color ranges (Hue, Saturation, Value/Luminescence) are easier for the computer to process (thus faster) and usually result in more accurate detection for targets with retro-reflective tape (which most do).

## Color Range

This filter blocks out pixels that are of incorrect color. This is by far the most intensive filter we use, and so reducing the pixels it has to work on greatly helps. 

## Gray Scale and Black & White

This filter converts the HSV color space to a gray scale color space, then filters out objects too dark or too light when converting to black & white. 

## Dilate and Erode

These filters take groups of pixels and either add or subtract pixel borders around them. Usually, we erode first (which removes pixels) to filter out objects that are very small, then we dilate to help smooth out the remaining on-screen objects.