# Welcome to the Windows-Camera wiki!

## Sharing applications
### Can Win32 applications use sharing mode, or is it only for UWPs?
The API for sharing apps is cleaner or more obvious in Media Capture (WinRT), which could be used in Win32/desktop applications besides UWPs. Additionally, sharing mode could also be used in Capture Engine (Win32) apps, but not in DirectShow apps.

### How can sharing mode be enabled in Capture Engine based API?
As for enabling sharing mode from within Win32, this requires a bit of hoops to reach since the API to enabled shared mode is only available through sensor groups.  

You need to enumerate cameras as you normally do, and pass that camera’s symbolic name to MFCreateSensorGroup API ([MFCreateSensorGroup function (mfidl.h) - Win32 apps | Microsoft Docs](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fwindows%2Fwin32%2Fapi%2Fmfidl%2Fnf-mfidl-mfcreatesensorgroup&data=04%7C01%7Cnaveent%40microsoft.com%7Ccc19a84ea0794899d8c608d982086e21%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637683794991765856%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C1000&sdata=%2Bqw2V9J8HkPLkBnm68BFzxm%2FaDCO7ka8WjjrEopaJys%3D&reserved=0)), this returns a IMFSensorGroup object.  

	 
Within that object is a collection if IMFSensorDevice objects (for a physical camera, it will always be 1).  That IMFSensorDevice has a method, SetSensorDeviceMode ([IMFSensorDevice::SetSensorDeviceMode (mfidl.h) - Win32 apps | Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/api/mfidl/nf-mfidl-mfcreatesensorgroup)).  That mode can be set to shared.  Then from the IMFSensorGroup object you got earlier, you can call CreateMediaSource ([IMFSensorGroup::CreateMediaSource (mfidl.h) - Win32 apps | Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/api/mfidl/nf-mfidl-imfsensorgroup-createmediasource)).  The resulting IMFMediaSource will be in shared mode and can be passed into Capture Engine (or Source Reader, depending on the API surface you’re using).
	 

**NOTE:**  This only works for cameras under the KSCATEGORY_VIDEO_CAMERA (or KSCATEGORY_SENSOR_CAMERA).  It will NOT work for legacy cameras that only register under the KSCATEGOR_VIDEO|KSCATEGORY_CAPTURE (which includes all the old tuner/capture cards and legacy webcam with pre-Windows 8 custom camera drivers).  Those types of cameras do not have sensor group.

## Miscellaneous topics
* [ How to update / change USB camera to use Microsoft's UVC driver](SwitchToUVCDriver)
