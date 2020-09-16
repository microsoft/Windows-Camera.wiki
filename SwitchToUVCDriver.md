# How to update / change USB camera to use Microsoft's UVC driver on Windows 10
[[back to main wiki page](Home)]

Most of the available USB webcams are UVC compatible cameras. This means that they will work with the UVC driver that is included in Windows (Inbox UVC driver).
One can try to switch to the Inbox UVC driver if facing any issues with their webcam and it is not already using the Inbox UVC driver. Please follow the steps below to do this, **admin rights are required**.

**Note:** Using the Inbox UVC driver might reduce some of functionalities of the cameras. E.g., Windows Hello face recognition may no longer work if it was supported by the original camera manufacturer's driver.

1. Open *Device Manager* 
   1. Press and hold the *Windows key* then press the *R* key to open "Run" window
   1. Type *devmgmt.msc* and click *OK*
1. Find the webcam from the list of devices shown in the Device Manager. It should appear either under *Cameras* or *Imaging devices*
   1. [[/images/SwitchToUVCDriver/ImagingDevices.png|alt=Device Manager - Imaging Devices]]
1. Right click the webcam device with your mouse and select *Update Driver*. This will open a new window looking similar as image below.
[[/images/SwitchToUVCDriver/UpdateDriver.png|alt=Update Drivers - How do you want to search for drivers]]
1. Click *Browse my computer for driver software* to advance to the next dialog, see the image below.
[[/images/SwitchToUVCDriver/LetMePick.png|alt=Update Drivers - Let me pick from a list of available drivers on my computer]]
1. Click *Let me pick from a list of available drivers on my computer* to advance to the selection dialog shown below.
[[/images/SwitchToUVCDriver/SelectUVC.png|alt=Update Drivers - Select the device driver you want to install for this hardware.]]
1. Click the *USB Video Device* to active the selection and then click *Next* button to complete the driver update.
[[/images/SwitchToUVCDriver/Done.png|alt=Update Drivers - Windows has successfully updated your drivers]]
1. Click *Close* button to acknowledge and go back to *Device Manager*. The webcam will now appear under *Cameras* category in the Device Manager list.
[[/images/SwitchToUVCDriver/Cameras.png|alt=Device Manager - Cameras]]


