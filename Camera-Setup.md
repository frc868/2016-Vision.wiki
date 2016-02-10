# Introduction

This wiki page will guide you through setting up some common cameras and connecting them to the code.

## URLs

Both the static and live viewing tools have menus to configure a network address for use as the source of the images to be processed.

### Live

Axis M1103 (mjpg has less latency than h264)  
    http://10.8.68.11/mjpg/video.mjpg  
    rtsp://10.8.68.11:554/axis-media/media.amp?videocodec=h264

Edimax IC-3100W  
    http://192.168.1.25/mjpg/video.mjpg  
    rtsp://admin:1234@192.168.1.25/ipcam_h264.sdp?tcp

### Static

Axis M1103  
    http://10.8.68.11/jpg/1/image.jpg  
(may need to configure)

Edimax IC-3100W  
    http://192.168.1.25/image.jpg  
(set under Network|LoginFree menu)

Shield (Rosewell?) SmartCam HD & Pan  
    rtsp://admin:123456@cayenne.linux.bogus/