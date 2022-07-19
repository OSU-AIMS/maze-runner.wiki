This page documents the basic functionality of the camera vision tools implemented in MazeRunner.


## Data Flow Diagram
<img src="https://user-images.githubusercontent.com/44533530/179769359-f6246b63-cfbe-46f7-bdf7-8b0510d7bd4e.png" width="800"> 


## Vision Process Overview
| Step | Image |
| ---- | ----- |
| 1 | <img src="https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step1_poses_annotated.jpg" width="500"> |
| 2 | <img src="https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step2_masked.jpg" width="500"> |
| 3 | <img src="https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step3_masked_rotated.jpg" width="500"> |
| 4 | ![](https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step4_masked_rotated_cropped.jpg) |
| 5 | ![](https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step5_cv2_cleanup.jpg) |
| 6 | ![](https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step6_maurer_cleaned.jpg) |
| 7 | ![](https://github.com/OSU-AIMS/maze-runner/blob/main/docs/maze_vision/imgs/debug_step7_solved_path.jpg) |



## Sensor Input
This package was designed for the Intel Realsense D435 or D455 camera models. These cameras are equipped with integrated RGB and depth sensors. Onboard processing enables the 

| [D455](https://www.intelrealsense.com/depth-camera-d455/) | [D435](https://www.intelrealsense.com/depth-camera-d435/) |
| ---- | ---- |
| <img src="https://www.intelrealsense.com/wp-content/uploads/2020/06/gallery_depth-camera-d455-front-view_960x600.jpg" width="450">  | <img src="https://www.intelrealsense.com/wp-content/uploads/2019/02/stereo_DT_d435_front-crop1a.png" width="500">  |
