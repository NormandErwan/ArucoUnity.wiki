Aruco Unity is made of three parts:

1. A [plugin](https://normanderwan.github.io/ArucoUnity/group__aruco__unity__lib.html) that wraps into a C interface the aruco, calib3d and ccalib modules of OpenCV.
2. A C# interface ([ArucoUnity.Plugin namespace](https://normanderwan.github.io/ArucoUnity/namespace_aruco_unity_1_1_plugin.html)) using the plugin to reproduce the OpenCV modules classes and functions.
3. [Unity scripts](https://normanderwan.github.io/ArucoUnity/group__aruco__unity__package.html) to calibrate cameras and to track markers directly in the editor with good performances.

You can code directly with the OpenCV C# equivalent interface but we advise you to work with and extend the Unity scripts. The Unity scripts were originally one camera display and tracking script and one calibration script. For performances and to support multiple cameras (fisheye, stereoscopics) we decoupled these scripts.

![Class diagram](http://www.plantuml.com/plantuml/svg/ZLD1RYen3Dtd5Ba0dE0l-1rKjQjsKGxW2GQb3GboF0lKSlSE10s6nAAxoEyz-zbwMMG6uc4Np1xS5spH_gV1fLNqVB3VKt75FdZscCUQZuoq0OVsjKjnuxS3GHzmV3Eb493CqKp23dP8SAiwJoY042dDxB-VsKpJjCistIcCCltlCwyBBNtU1pXaTQKBGVCcMqk-FDexq0WnqjsK5yX2U6L9xIgkVUP4x5FKJKhM0wUAI3NpGAS1Dgbt4TkzzP_e-BGNz9a975iN8EUIseAQ9lQKWDP6q8fFWKr3FcXyj8w_H1w5YQPbws1T38gCLdKHKW6fhOeRjKzPewreMTRv-czG5SVgNvIp2UvKBsq4qX429sgGw-lSfg23u7k2Ssog98W82PuUylcy8NaOSLrrJLHPeiswTosmvm3RRDgwKykAUpxE0kDws8LV)

*Overview class diagram of the Unity scripts.*