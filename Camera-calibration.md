Marker tracking requires to calibrate the camera. If you're not familiar with camera calibration, read this [OpenCV tutorial](https://docs.opencv.org/master/d4/d94/tutorial_camera_calibration.html).

Use the Calibration scene:

- Open the `Assets/ArucoUnity/Scenes/Calibration`.
- Configure the following properties of the `ArucoCameraWebcam` GameObject:
  - The `Undistortion Type`: "Pinhole" by default.
  - The `Camera Id`: "0" by default if you have only one camera.
  - The `CameraParametersFilePath` is optional: it will be filled automatically.
- Activate the "ArucoCalibrator" GameObject corresponding to the selected `Undistortion Type`: "ArucoCalibratorPinhole" by default.
- Configure the `Calibration Board` used by the activated "ArucoCalibrator" according to the physical board you're going to use to calibrate your camera. Create a board with the Creation scene if you don't have any and print the generated image.
- Run the scene and interact with the UI to calibrate your camera. The calibration file will be automatically created and saved when the "Calibrate" button is triggered.