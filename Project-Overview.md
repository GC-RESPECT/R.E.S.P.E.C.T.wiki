# Sensor-based 360 video walk-in-place navigation in VR

## 1.  Introduction

   People like to share their experiences. The way we share experiences has evolved, a long time ago, through words, then through writings, then through photography, then through video. And now, many people have registered their accounts on SNS such as Instagram and Facebook, sharing their experiences with writings and photos, and the number is steadily increasing. We thought people could share their experiences a little more efficiently through 360 video, following words, writing, photography, and 2D video. And we also thought that the environment that could accentuate characteristics of 360 video was virtual reality using HMD.

   So, we've been working on a project on ‘sensor-based 360 video walk-in-place navigation in VR.

## 2.  Overview

   Users play a 360 video taken where they
   want to experience them via smartphones mounted on HMD. After wearing HMD, the
   user moves within the video through walking-in-place. The playback speed of the
   video is adjusted to the user's walking speed, which makes the user feel like
   they are really walking in their own place.

## 3.  Key Contents

   ![diagram](https://user-images.githubusercontent.com/32897307/59149557-803d5d00-8a51-11e9-950a-08bb934010b3.png)

   ### 1) Sensor Part

   Sensor data (acceleration and gyro) are collected at 50 Hz from Smartphones that are equipped on HMD. Then, perform FFT to determine the frequency of the filter. As a result, we found that 5 Hz is appropriate and applied a 5 Hz-based low pass filter. And we obtained velocity and distance value through calculating integral and double integral.

   ### 2) Video Playing Part

   When playing 360 video, GPS data is loaded as well. Data on the user's speed, distance, and rotation degree of the head are obtained from the sensor part. Play 360 video to suit the user's speed and direction.

   ### 3) Server Part

   In addition to 360 videos, the server stores GPS information and timestamp of 360 videos. Match the information from GPS to the timestamp of a 360 video segment played by the user to locate the path of the user's movement. Later, the user can check the web page for information such as the 360 video, route, and travel distance he or she experienced.