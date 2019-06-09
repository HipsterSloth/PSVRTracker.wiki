# Color Calibration
## HSV Filtering
In order to track the a colored LED with a camera, we need to subtract the colored bulb from the rest of the background. This is done by:

  1. Fetching the source RGB image from the camera
  2. Converting the image into the Hue-Saturation-Value or "HSV" color space
  3. Throw out all pixels that don't fall within the HSV ranges that correspond to tracking color

  [[images/ColorFilter/HSVFilter.jpg]]

While every LED is set to a known tracking color, how each camera actually SEES the tracking color varies dramatically based on the lighting conditions. Therefore the HSV filter values can't just be set to some hard coded presets and be expected to work in all cases. We have to manually adjust the HSV filter to local lighting conditions.

  [[images/ColorFilter/HSVRanges.jpg]]

Additionally, the exposure and gain camera settings need adjustment depending on lighting conditions to make the the LED pop in the video frame. Typically an exposure settings around 16-32 (on a PS3EYE) and a gain setting between 50-75 (on a PS3EYE) works in many lighting conditions.

  [[images/ColorFilter/GainExposure.jpg]]

## Future Work: Automatic Color Calibration
Ideally this color calibration would be done automatically. PSMoveAPI, the library that inspired this project, does an automatic blink calibration every time tracking is enabled. This process would try and compute an ideal exposure and saturation settings. Unfortunately it was difficult to get this to work in certain lighting conditions with some tracking colors and it was difficult to know how it was failing. So the approach I started with in this library is to set the HSV filter and camera settings manually and verify that they filter the tracking color correctly as a baseline. 

There are some known techniques based on using image statistics to generate these thresholds more automatically. One approach I've seen mentioned that is supposed to better compute good HSV thresholds ia called "Histogram Backprojection". There is an example write up [here](https://docs.opencv.org/master/dc/df6/tutorial_py_histogram_backprojection.html#gsc.tab=0) on the technique

# Camera Hardware
## PS3Eye Webcamera
Originally the only controller tracking work was done with the [PS3 Eye Camera](https://en.wikipedia.org/wiki/PlayStation_Eye). It has the advantage of being a super cheap 60fps web camera.  However, the PS3 Eye Camera isn't a standard windows web camera and thus can't be used out of the box in Windows. PSVRTracker uses [WinUSB Drivers](https://github.com/HipsterSloth/PSVRTracker/tree/master/drivers/WinUSB/PS3_Eye_Video_Interface_0) + [custom code](https://github.com/HipsterSloth/PSVRTracker/tree/master/src/psvrservice/PSVRTracker/PSEye) to communicate with the PS3 Eye and get video frame data.

## Standard Windows Webcameras
Since there are many other popular and affordable web cameras with higher resolution than the PS3 Eye it would be ideal to support these as well. A standard Windows web camera can be accessed using [Windows Media Framework](https://en.wikipedia.org/wiki/Media_Foundation). A [WindowsMediaFramework camera wrapper](https://github.com/HipsterSloth/PSVRTracker/tree/master/src/psvrservice/WMFTracker) was added to PSVRTracker to support this use case. However you still need a way to filter out useful camera modes since not all resolutions and framerates are good for tracking. Therefore a camera filter JSON file is also needed for each camera that the tracking system wants to support. Some examples can be found in PSVRTracker [here](https://github.com/HipsterSloth/PSVRTracker/tree/master/resources/supported_trackers).

## Stereo Web Cameras, Part 1
Both the PS3 Eye Camera and the Logitech C920 are "Monoscopic" (single lens) web cameras. Another class of web cameras useful for tracking are [Stereo Cameras](https://en.wikipedia.org/wiki/Stereo_camera), which have two lenses side-by-side. Unlike monoscopic cameras, a stereo camera can be used to compute a depth map or "disparity map" for every single pixel from a single video frame (I go into more detail about stereo tracking later):

  [![Disparity Map Demo](http://img.youtube.com/vi/bsA6RKUUA3M/0.jpg)](http://www.youtube.com/watch?v=bsA6RKUUA3M)

The PlayStation 4 has a [stereo web camera](https://en.wikipedia.org/wiki/PlayStation_Camera) that is used to track the [PSVR headset](https://en.wikipedia.org/wiki/PlayStation_VR), [PSMove Controllers](https://en.wikipedia.org/wiki/PlayStation_Move) and the [DualShock 4](https://en.wikipedia.org/wiki/DualShock#DualShock_4). While the PS4 Camera is actually just a USB3 camera, it has a non-standard plug that needs hand built adapter if you want to use it on the PC.

  [![PS4 Camera Adapter](http://img.youtube.com/vi/s4TEDbcK1dU/0.jpg)](http://www.youtube.com/watch?v=s4TEDbcK1dU)

The PS4 camera also is not a standard windows web camera so it too needs a custom driver to initialize correctly. A [WinUSB driver](https://github.com/HipsterSloth/PSVRTracker/tree/master/drivers/WinUSB/PS4Camera_Boot) + [some custom code](https://github.com/HipsterSloth/PSVRTracker/blob/master/src/psvrservice/Device/Manager/TrackerManager.cpp#L409-L502) is used to upload some [firmware](https://github.com/HipsterSloth/PSVRTracker/tree/master/resources/firmware) to the PS4 Camera, at which point it turns into a normal WMF supported webcamera.

Since the PS4 camera is a bit of a hassle on the PC I also looked into alternative stereo web cameras. Unfortunately most stereo web cameras are used for industrial or resource purposes and thus are very expensive. There was one relatively inexpensive one I found and tested with called the [ELP 920P Stereo Camera](https://www.amazon.com/ELP-Industrial-Application-Synchronized-ELP-960P2CAM-V90-VC/dp/B078TDLHCP). I supports the same resolution and 60fps frame rate as the PS4 Camera.

## USB Bandwidth
Often the single biggest complication with optical tracking on the PC is USB bandwidth. Multiple USB ports on a PC share the same USB root hub. A USB2.0 root hub has a maximum bandwidth of 480 Mbit/s (60 MB/s) to share among all of it's connected ports, while a USB3.0 root hub has 5.0 Gbit/s (625 MByte/s). This seems like a lot until you realize that a PS3Eye webcamera running at 640x480@fps using YUV442 video encoding (2bytes per pixel) consumes 36MB/s. So on a USB2 root hub you can't even run two PS3Eye cameras at 60fps. 

To make matters more confusing for users it's not really obvious how many USB root hubs they have, which ports are connected to which root hub, or how heavily utilized a given root hub is. There are tools for analyzing/inspecting this sort of thing (Windows device manager, USBlyzer, etc) but they aren't very user friendly. Most camera troubleshooting devolves into having users shuffle around what they have plugged in or just buying a dedicated [USB3.0 expansion card](https://www.amazon.com/Inateck-Superspeed-Ports-PCI-Expansion/dp/B00FPIMICA).

## Video Codecs
To help lessen USB bandwidth burden it's really important to pick the right video codec. It turns out that the PS3 Eye camera also supports a [Bayer Filter](https://en.wikipedia.org/wiki/Bayer_filter) option that cuts the bandwidth requirement in half (1 byte per pixel) at the cost of lower color resolution, but this seems to be fine for tracking purposes. You can also lower the frame rate of the PS3 Eye camera, but anything below about 40fps tends to not work as well for fast motion due to motion blur of the tracking LED image. 

A lot of standard windows web cameras support the [MJPG](https://en.wikipedia.org/wiki/Motion_JPEG) format, which is just JPG encoding each video frame on the fly. This helps tremendously with the USB bandwidth but the savings it can be quite variable since JPG encoding isn't fixed BytePerPixel size like YUYV or Bayer. You can see this manifest on an MJPG stream if you turn the exposure setting up. When the image is mostly dark MJPG can compress it well. As the exposure increases more of the background can be seen which means the JPG encoding can't compress it as well. If there isn't enough USB bandwidth overhead suddenly the video stream will start stuttering.

It's also worth calling out the insane USB bandwidth PS4 Camera uses. The PS4 Camera supports 3 image frame sizes: 

  320x200, 640x408, and 1280x808 

Since it's stereo image (left and right image) you have to double the horizontal pixel width so: 

  640x200, 1280x408, and 2560x808

Except it turns out that when you use the 640x408 frame size the camera also includes the lower resolution 320x200 frames as well (2 high res frames and 2 low res frames), so the actual video frame width is 1748x408. The low res frames don't have the same image span as the higher res ones so the resulting raw frame looks a bit weird on the right side of the image: 

  [[images/StereoCamera/EyeLab.png]]

Finally if you select 1280x808 frame size you get the 640x408 and 320x200 frames (6 frames total) for a total video frame size of 3448x808. The PS4 camera only supports the YUV442 (2 bytes per pixel) so if you are running at 60fps you are transferring a whopping 334MB/s! Since a USB3 root hub can "only" handle 625 MByte/s max you are only getting 1 PS4 per root hub at that resolution and frame rate. This is another reason why I think using a camera like ELP 920P might be a better bet on the PC depending on the tracking setup you want.

You might also be wondering why the PS4 camera includes the lower resolution frames. I believe this is an optimization for finding tracking LEDs more cheaply. It's expensive to search an entire HD video frame for a LED so if you can find the LED in a lower resolution frame first and get a bounding box, then you can extract the LED contour information in a higher resolution frame.

# Camera Lens Calibration
## Pinhole Camera Model
In order to compute an LEDs real world position relative to a web camera we need a mathematical model that describes how a light ray travels from a point in the world through the camera lens and arrives at cell in the image sensor (typically a CCD chip a few mm in size). For most web cameras the [pinhole camera model](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html) is used, which is a function of "focal length" and "distortion". 

  [[https://de.mathworks.com/help/vision/ug/camera_calibration_focal_point.png]]

The "focal length" of a camera is used to relate the size of an object in the real world to the size of it's projection on the camera image sensor. The focal length of a camera is inversely proportional to it's field of view. Thus given the size of an object's projection (image size in pixels), the size of each cell in the camera CCD (in mm), and the focal length (in mm) you can solve for it size in the real world. If you know how big the object actually is (like a PSMove Controller bulb) then you can solve for distance from the camera.

  [[https://study.com/cimages/multimages/16/camerafocus.jpg]]

However camera lenses aren't perfect and will distort the image for light rays more as they approach the edge of the lens. The amount of distortion is pretty slight for most web cameras, but it's enough that it can through of positional estimates enough that's it's worth accounting for. There are two types of distortion that can occur: radial and tangential. 

Radial distortion warps the image symmetrically around the center of the camera lens. It is typically the only kind of distortion we see in most web cameras:

  [[https://de.mathworks.com/help/vision/ug/calibration_radial_distortion.png]]

Tangential distortion is caused by the image sensor not being parallel to the alignment of the camera lens. This is usually not common.

  [[https://de.mathworks.com/help/vision/ug/calibration_tangentialdistortion.png]]

## Computing Distortion and Focal Lengths
If you have the full hardware spec sheet for a camera it's possible to directly calculate the focal length. This has been done in the past for the PS3Eye camera. I've personally never seen any information posted about lens properties though. In practice focal length and distortion calibration has been done using a calibration app. The OpenCV computer vision library has [calibrateCamera](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#calibratecamera) function that uses several images of a [checkerboard pattern](https://github.com/HipsterSloth/PSVRTracker/blob/master/misc/calibration/camera-calibration-checker-board_9x7.pdf) of a known size. Since the size of the squares in the calibration mat is known the focal length can be computed. And since the grid is straight we can measure the amount of distortion we see. It's basically a non-linear optimization problem turning the focal length and distortion parameters to best fit the measured data. You can see the process in action here:

  [![Calibration Demo](http://img.youtube.com/vi/ViPN810E0SU/0.jpg)](http://www.youtube.com/watch?v=ViPN810E0SU)

I've implemented this calibration process in the PSVRConfigTool [here](https://github.com/HipsterSloth/PSVRTracker/blob/master/src/psvrconfigtool/AppStage_MonoCalibration.cpp). You input the size of the grid square (in mm) and then take 20 snapshots of the grid pattern from various angles. It's probably apparent from the above video that this can be a very error prone process because it's so sensitive to quality of the samples that the user takes. Because of this I recommend building a database of calibrations for known cameras rather than making users also calibrate from the start. If they really want to add support for a camera they can. Also I've noticed that the calibrateCamera() method has only returned consistent and reasonable calibration results with the following flags:

  * cv::CALIB_FIX_ASPECT_RATIO = The functions considers only Y focal length as a free parameter
  * cv::CALIB_FIX_PRINCIPAL_POINT = The principal point is not changed during the global optimization
  * cv::CALIB_ZERO_TANGENT_DIST = Tangential distortion coefficients (p1,p2) are set to zeros and stay zero
  * cv::CALIB_RATIONAL_MODEL = Radial distortion coefficients k4, k5, and k6 are enabled
  * cv::CALIB_FIX_K3 = Radial distortion coefficients k3 is not changed during the optimization
  * cv::CALIB_FIX_K4 = Radial distortion coefficients k4 is not changed during the optimization
  * cv::CALIB_FIX_K5 = = Radial distortion coefficients k5 is not changed during the optimization

In PSVRTracker all of this camera lens calibration info is stored in the `resources\supported_trackers` folder. Here is what the calibration file looks like for the `Sony_PS3EYE_MonoCamera.json`:

```
{
	"version":                   1,
	"friendly_name":             "Sony PS3EYE Camera",
	"usb_product_id":            8192,
	"usb_vendor_id":             5141,
	"supported_modes":[
		{
			"mode_name":                 "640x480(60FPS)",
			"is_frame_mirrored":         false,
			"is_buffer_mirrored":        false,
			"frame_rate":                60.0,
			"frame_width":               640,
			"frame_height":              480,
			"buffer_format":             "BEYER",
			"intrinsics_type":           "mono",
			"hfov":                      60.0,
			"vfov":                      45.0,
			"zNear":                     10.0,
			"zFar":                      200.0,
			"camera_matrix":             [ 604.1783809256024, 0.0, 320.0, 0.0, 604.1783809256024, 240.0, 0.0, 0.0, 1.0 ],
			"distortion.k1":             0.015861621530855057,
			"distortion.k2":             0.09840206266336657,
			"distortion.k3":             0.0,
			"distortion.k4":             0.0,
			"distortion.k5":             0.0,
			"distortion.k6":             0.4512905272272733,
			"distortion.p1":             0.0,
			"distortion.p2":             0.0
		}
	]
}
```

## Future Work: Better focal length calibration
The calibrateCamera() does a pretty decent job at computing radial distortion coefficients, but I've had a hard time getting completely accurate focal length. It gets close, but when you try use the computed focal length to estimate a distance to a known sized object I'll see errors of around a few cm at a distance of about a meter from the camera. If you are just using a single camera for tracking this isn't too much of a problem, but can become a problem when you use multiple cameras of different types for triangulation (more on that later). I think it might be better to have a separate focal length tool that measures a PSMove controller bulb (known size) at regular known distances from the camera being calibrated (along a ruler pointed away from the camera).
				
## Stereo Web Cameras, Part 2
As mentioned earlier, if you have two lenses in stereo camera configuration and either the scene you are capturing is static OR if the left and right video frames are captured at the same instant, you can use the principal of [image disparity](https://docs.opencv.org/3.4/dd/d53/tutorial_py_depthmap.html) to compute the depth of every pixel in the stereo image. This is done by comparing the location of a pixel in the left image with it's corresponding pixel in the right image. But for a given pixel in the left image, how do you find it's corresponding pixel in the right image? 

If you know the position and rotation of the right camera relative to the left camera you can use [epipolar geometry](https://en.wikipedia.org/wiki/Epipolar_geometry) to find corresponding pixel. Imagine a chopstick pointed directly at the left camera such that it appears as a dot in the left image. On the right camera it will appear as a tilted line because it's not directly facing the right camera. The line that the chopstick forms in the right camera is called the "epipolar line" of the point in the left image. If you know position and rotation of the right camera relative to the left camera (also called the "Fundamental Matrix" or 'F') you can compute this epipolar line. 

[[https://www.researchgate.net/profile/James_Heineck/publication/288786130/figure/fig2/AS:548604189384704@1507808839176/Epipolar-geometry-Ref-28-Points-O-A-and-O-B-are-the-optical-centers-of-cameras-A-and.png]]

So to find a corresponding pixel in the right image you simply need to search for a matching feature (color, edge, etc) along the epipolar line for the left pixel. It turns out that when you have two perfectly horizontally aligned cameras the epipolar line in the right image is a horizontal line at the same y-coordinate as the pixel in the left image. The left and right images are said to be "rectified" in this case. Once we find the corresponding pixel in the right image the difference in the x positions left and right image combined with the focal length of the lenses allows you to compute the distance of that pixel from the camera:

  [[images/StereoCamera/StereoDepth.jpg]]

You can actually combine the Fundamental Matrix with the camera lens properties into a "Stereo Reprojection Matrix" or 'Q'. This 'Q' matrix combined with the disparity you calculated for a pixel can be used to calculate the 3D location of the point that corresponds to the projected pixel location. If you are curious, the is a derivation of the 'Q' matrix and it's usage [here](https://answers.opencv.org/question/187734/derivation-for-perspective-transformation-matrix-q/). However the 'Q' matrix can be computed by OpenCV's [stereoRectify](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html) function. An example of taking the disparity of two pixels and computing the 3d position can be found in PSVRTracker's [triangulate_stereo_projection](https://github.com/HipsterSloth/PSVRTracker/blob/master/src/psvrservice/Device/Model/StereoPointCloudTrackingModel.cpp#L225-L306) function.

## Stereo Camera Calibration
As was the case for monocular web cameras, OpenCV has a function for computing part of the calibration parameters for a stereo camera. The [stereoCalibrate](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#stereoCalibrate) function uses several images of the same [checkerboard pattern](https://github.com/HipsterSloth/PSVRTracker/blob/master/misc/calibration/camera-calibration-checker-board_9x7.pdf) of a known size.

  [![Stereo Calibration Demo](http://img.youtube.com/vi/MVFANFDn3e8/0.jpg)](http://www.youtube.com/watch?v=MVFANFDn3e8)

I've implemented the stereo calibration process in the PSVRConfigTool [here](https://github.com/HipsterSloth/PSVRTracker/blob/master/src/psvrconfigtool/AppStage_StereoCalibration.cpp). You input the size of the grid square (in mm) and then take 20 snapshots of the grid pattern from various angles, making sure that the pattern if fully visible to both left and right cameras. It's probably apparent from the above video that this can be a very error prone process because it's so sensitive to quality of the samples that the user takes. Because of this I recommend building a database of calibrations for known stereo cameras rather than making users also calibrate from the start. If they really want to add support for a camera they can. Also I've noticed that the stereoCalibrate() method has only returned consistent and reasonable calibration results with the following flags:

  * cv::CALIB_FIX_ASPECT_RATIO = The functions considers only Y focal length as a free parameter
  * cv::CALIB_SAME_FOCAL_LENGTH = Assume both left and right camera have the same focal lengths
  * cv::CALIB_ZERO_TANGENT_DIST = Tangential distortion coefficients (p1,p2) are set to zeros and stay zero
  * cv::CALIB_RATIONAL_MODEL = Radial distortion coefficients k4, k5, and k6 are enabled
  * cv::CALIB_FIX_K3 = Radial distortion coefficients k3 is not changed during the optimization
  * cv::CALIB_FIX_K4 = Radial distortion coefficients k4 is not changed during the optimization
  * cv::CALIB_FIX_K5 = = Radial distortion coefficients k5 is not changed during the optimization

The stereoCalibrate() will compute the focal lengths, distortion coefficients and the transform of the right camera relative to the left camera. But there is one more step needed. Recall earlier that we wanted "rectified stereo images" so that the epipolar lines were horizontal and lined up in both images? The [stereoRectify](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#stereoRectify) is used to compute additional rectification transforms (rotation and translation) for points on the left and right images. This function will also compute the Stereo Reprojection Matrix 'Q' mentioned earlier that is used to take a disparity measurement and compute a 3d point. 

  [[https://docs.opencv.org/2.4/_images/stereo_undistort.jpg]]

In PSVRTracker all of this stereo camera lens calibration info is stored in the `resources\supported_trackers` folder. Here is what the calibration file looks like for the `Sony_PS4_StereoCamera.json`:

```
{
	"version":                   1,
	"friendly_name":             "Sony PS4 USB 3.0 Stereo Camera",
	"usb_product_id":            1418,
	"usb_vendor_id":             1449,
	"supported_modes":[
		{
			"mode_name":                       "1748x408(60FPS)",
			"is_frame_mirrored":               true,
			"is_buffer_mirrored":              false,
			"frame_rate":                      60.0,
			"frame_width":                     640,
			"frame_height":                    400,
			"buffer_pixel_width":              1748,
			"buffer_pixel_height":             408,
			"frame_sections":                  [{"x":48,"y":0},{"x":688,"y":0}],
			"buffer_format":                   "YUY2",
			"intrinsics_type":                 "stereo",
			"hfov":                            60.0,
			"vfov":                            45.0,
			"zNear":                           10.0,
			"zFar":                            200.0,
			"left_camera_matrix":              [ 697.9107197227819, 0.0, 253.93118993999929, 0.0, 697.9107197227819, 38.333404331472714, 0.0, 0.0, 1.0 ],
			"right_camera_matrix":             [ 697.9107197227819, 0.0, 150.66790851956384, 0.0, 697.9107197227819, -4.4209951004440615, 0.0, 0.0, 1.0 ],
			"left_distortion_cofficients.k1":  -0.2480108519723502,
			"left_distortion_cofficients.k2":  -0.18718527831596735,
			"left_distortion_cofficients.k3":  0.1478780085676167,
			"left_distortion_cofficients.p1":  0.0,
			"left_distortion_cofficients.p2":  0.0,
			"right_distortion_cofficients.k1": -0.3106652390551932,
			"right_distortion_cofficients.k2": 0.10730969655612807,
			"right_distortion_cofficients.k3": -0.033731268270381344,
			"right_distortion_cofficients.p1": 0.0,
			"right_distortion_cofficients.p2": 0.0,
			"left_rectification_rotation":     [ 0.9988758153367525, 0.046224961515971955, 0.010505163881860916, -0.04648084111511802, 0.9985915852983812, 0.025580797104410816, -0.009307896892907522, -0.026040328417913445, 0.9996175590451172 ],
			"right_rectification_rotation":    [ 0.9898104831718865, -0.0064323878398521135, -0.1422456740632716, 0.0027483698571475223, 0.9996560729879099, -0.02608030294146847, 0.14236451055710864, 0.025423613532858953, 0.9894877391907223 ],
			"left_rectification_projection":   [ 626.6889475904168, 0.0, 241.70604515075684, 0.0, 0.0, 626.6889475904168, -14.245504140853882, 0.0, 0.0, 0.0, 1.0, 0.0 ],
			"right_rectification_projection":  [ 626.6889475904168, 0.0, 241.70604515075684, -39408.1200582833, 0.0, 626.6889475904168, -14.245504140853882, 0.0, 0.0, 0.0, 1.0, 0.0 ],
			"rotation_between_cameras":        [ 0.9872448926790524, 0.04479123189539892, 0.1527784913671389, -0.05312665211981772, 0.9972887665518325, 0.05091831639070963, -0.15008357909400416, -0.05838545756279675, 0.9869478494994133 ],
			"translation_between_cameras":     [ -62.242314158823326, 0.40448824449349574, 8.944843566828835 ],
			"essential_matrix":                [ 0.4145025490060706, -8.944208238995348, -0.05624757175054573, -0.5107981528847709, -3.233395429460345, 62.79649781257273, 2.907396817923292, -62.091678241542645, -3.2310709489983704 ],
			"fundamental_matrix":              [ -1.5767063911319926e-06, 3.402244528496942e-05, -0.000754498027723598, 1.9430006260830975e-06, 1.2299357991674101e-05, -0.1676738143056787, -0.007472260198639971, 0.15976611514786102, 1.0 ],
			"reprojection_matrix":             [ 1.0, 0.0, 0.0, -241.70604515075684, 0.0, 1.0, 0.0, 14.245504140853882, 0.0, 0.0, 0.0, 626.6889475904168, 0.0, 0.0, 0.015902533454109576, -0.0 ]
		}
	]
}
```

# Monocular Pose Estimation

# Stereo Pose Estimation

# Multi-Camera Tracking

# Sensor Fusion
## Dealing with Yaw Drift
## Kalman Filter

# Performance Optimization
## GPU Acceleration
## Algorithm optimization
