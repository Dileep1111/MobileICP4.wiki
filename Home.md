# **Accessing Android hardware**


Youtube Link: https://youtu.be/33GUUiqwins


## Its Important to set all permissions for android hardware in manifest.xml file

 The below figure is manifest.xml file


![fig1](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/manifest_permissions1.png?raw=true)

For capturing images and video we use the android.hardware.camera2 API or cameraIntent.
To capture images we use MediaStore.ACTION_IMAGE_CAPTUREor MediaStore.ACTION_VIDEO_CAPTURE as an intent action type


Camera Using Bitmaps


![fig2](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/camera_bitmap2.png?raw=true)


![fig3](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/camera1_3.jpg?raw=true)


![fig4](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/cameracapture4.jpg?raw=true)


![fig5](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/cameraBitmap5.jpg?raw=true)


**Save files on device storage**


Here we used _FileAPIs_ to read and write files in Android file system.
We are reading using FileInput/Output Stream, BufferedReader.

![fig6](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/file_save_code6.png?raw=true)

![fig7](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/filesave7.png?raw=true)

![fig8](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/filesave8.png?raw=true)

**Location using GPS and google maps API**



We use Location Manager as the central component of location framework
Location Provider is used to query for the user's last known location
The Package android.location contains the classes and methods for accessing location


![fig9](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/map_code9.png?raw=true)

![fig10](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/gpgmarker10.jpg?raw=true)

![fig11](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/Audio_code11.png?raw=true)

![fig12](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/Audio_codenew.png?raw=true)



**Accelerometer using Android Hardware Components**


![fig13](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/accelarometer1_12.jpg?raw=true)

![fig14](https://github.com/Dileep1111/MobileICP4/blob/master/Source/ScreenShots/accelarometer2_13.jpg?raw=true)