# How to configure your USB camera to use Microsoft's in-box UVC driver on Windows 10
[[back to main wiki page](Home)]

Most available USB webcams are UVC (standard USB Video Class) compatible cameras. They will work with the UVC driver that is included in Windows (the in-box UVC driver).
If your webcam is not working correctly, swapping to the in-box UVC driver may resolve the issue. Please follow the steps below to change drivers (**admin rights are required**).

**Note:** The in-box UVC driver may not support all the features of your camera. For example, Windows Hello face recognition may no longer work if it was supported by the camera manufacturer's driver using custom USB extensions not supported by the in-box driver.

1. Open *Device Manager* 
   1. Press and hold the *Windows key* then press the *R* key to open "Run" window
   1. Type *devmgmt.msc* and click *OK*
1. Find the problem webcam from the list of devices shown in the Device Manager. It should appear either under *Cameras* or *Imaging devices*  
[[/images/SwitchToUVCDriver/ImagingDevices.png|alt=Device Manager - Imaging Devices]]
1. Right click the webcam device with your mouse and select *Update Driver*.  
[[/images/SwitchToUVCDriver/UpdateDriver.png|alt=Update Drivers - How do you want to search for drivers]]
1. Click *Browse my computer for driver software* to advance to the next dialog  
[[/images/SwitchToUVCDriver/LetMePick.png|alt=Update Drivers - Let me pick from a list of available drivers on my computer]]
1. Click *Let me pick from a list of available drivers on my computer*  
[[/images/SwitchToUVCDriver/SelectUVC.png|alt=Update Drivers - Select the device driver you want to install for this hardware.]]
1. Click the *USB Video Device* to select it and then click *Next* button to complete the driver update.  
[[/images/SwitchToUVCDriver/Done.png|alt=Update Drivers - Windows has successfully updated your drivers]]
1. Click *Close* button to acknowledge and go back to *Device Manager*. The webcam will now appear under *Cameras* category in the Device Manager list.  
[[/images/SwitchToUVCDriver/Cameras.png|alt=Device Manager - Cameras]]


