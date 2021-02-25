# Remote 3D Face Reconstruction by Means of Autonomous Unmanned Aerial Vehicles

##  <div id="banner" style="overflow: hidden;justify-content:space-around;">
    <div class="" style="max-width: 20%;max-height: 20%;display: inline-block;">
        <img src="https://github.com/ldema/Remote3D/blob/main/imgs/Subject04_1k.png">
    </div>

    <div class="" style="max-width: 100%;max-height: 100%;display: inline-block;">
        <img src="https://github.com/ldema/Remote3D/blob/main/imgs/Subject04_4k.png">
    </div>

    <div class="" style="max-width: 20%;max-height: 20%;display: inline-block;">
        <img src="https://github.com/ldema/Remote3D/blob/main/imgs/Subject04_halfbody.png">
    </div>
    <div class="" style="max-width: 20%;max-height: 20%;display: inline-block;">
        <img src="https://github.com/ldema/Remote3D/blob/main/imgs/FigDroneSimulator.png">
    </div>
    </div>

## Abstract
The 3D face model of an individual includes a rich level of information useful in many applicationscenarios.  Currently, the 3D reconstruction from images is obtained through multiple acquisitions atdifferent distances and angles in a controlled environment.   ”In the wild” conditions,  or in case ofinadequate acquisition systems, the 3D reconstruction becomes a strongly error-prone problem.  Thispaper illustrates a system that creates 3D face models from images taken by unmanned aerial vehiclesin  a  completely  automatic  way.   The  proposed  method  is  adaptive,  dynamic,  and  contactless.   Nohuman intervention is required for image acquisition. Experimental results obtained by comparing theideal 3D reconstructions, obtained in controlled and cooperative conditions, with those obtained bythe drone during flight at different resolutions show the high overlapping of the models reconstructedand a low co-registration error.  Given the free mobility of the UAVs, the system is suitable, amongothers, for biometric applications and open-air access control over large areas
## Keywords
UAV, Biometrics, Autonomous Flight, 3D Face Reconstruction, Human Computer Interaction

# Prerequisites

## Hardware
+ Acquisition Devices: The hardware used is not particularlyhigh-end. The most exotic item is a DJI Phantom 4 Pro+dronewith a 30 min flight time, 7 km control distance, 72 km/h flightspeed, 4K 60fps video resolution, 30 M sensors distance, Ob-stacle sensing 5 Directions, 6 Camera navigation system, maincamera specification (FOV) 84° 8.8 mm/24 mm (35 mm for-mat equivalent) f/2.8 - f/11 auto focus at 1 m−∞.  In additiona  smartphone  Samsung  S8  with  12  MP,  f/1.7,  26mm  (wide),1/2.55”, 1.4μm, dual pixel PDAF, OIS, back camera.
+ Computation system: The reconstruction was computed onan Asus laptop with Intel®Core™i7 6700HQ Processor, In-tel®HM170 Chipset, NVIDIA®GeForce®GTX 1070 with8GB VRAM, 16GB DDR4 2133MHz SDRAM

## Software
+ [Google  Mobile  Vision  API](https://developers.google.com/vision): The  Mobile  Vision  API  is  aframework that allows the identification of specific objects, likefaces,  bar-codes,  and  text,  present  in  photos  or  videos.   Theframework  is  part  of  the  ML  Kit  (Machine  learning  for  mo-bile developers Kit), an easy-to-use and powerful package thatbrings Google’s expertise in machine learning to mobile devel-opers.  It includes pretrained detectors that work in real-time.They locate and describe the object in any orientation withinimages or video frames.  The Face detector, used in this work,return the coordinates of the areas containing human faces. Fur-thermore, it is able to extract the positions of facial landmarks such  as  contours  of  facial  features:  eyes,  ears,  cheeks,  nose,and mouth. The response times of this detector allow real-timeprocessing of the video stream from the drone.
+ [DJI Mobile SDK software](https://developer.dji.com/): The DJI Mobile SDK is a soft-ware development kit designed to give developers software ac-cess to the capabilities of DJI’s aircraft. The SDK provides highlevel calls for low level functionality such as flight stabiliza-tion, battery management, and signal transmission and commu-nication, thus simplifying application development.  The SDKincludes a library/framework that can be imported into an An-droid or iOS app.  Many product features and capabilities areaccessible to developers through the SDK: developers can auto-mate the flight, control the camera and gimbal, receive real timevideo and sensor data, download saved media from the product,and monitor the state of the other components.  Many of thesecapability have been used in this work.  Some issues that needto be addressed include the following.  An aircraft can have amass of several 2.80 kilograms and move at speeds of up to 20m/s.  While the ability to programmatically change position isquite powerful, attention has to be paid to the things and peo-ple around it (Kinetic Energy).  DJI’s aircraft moves in spaceshared by other people,  structures and aircraft.   DJI providesa geofencing system to prevent aircraft from entering criticalspace, even if developers and users must also pay attention tothe aircraft movements to avoid accidental and risky impacts(Share Space).  Wireless connectivity can be unpredictable inchallenging wireless environments. It can take hundreds of mil-liseconds  for  a  command  to  be  transferred,  assuming  it  everdoes.  There can be unexpected consequences in the physicalworld (Highly Asynchronous Process).Fig. 1 illustrates how the DJI Mobile SDK fits into a mobileapplication,  and how it is connected to a DJI aircraft.  WhileFig. 2 shows the flight simulator during an application test.  Amobile application is built with the DJI Mobile SDK, the plat-form SDK (iOS or Android) and is run on a Mobile Device suchas an Apple iPhone, iPad, Nexus phone, Nexus tablet or others.
+ [3DF ZEPHYR software](https://www.3dflow.net/it/software-di-fotogrammetria-3df-zephyr/) : By means of the 3DF Zephyr soft-ware,  it is possible to reconstruct 3D models of objects frommultiple photos.  The software does not require specific hard-ware  requirements,  but  it  is  able  to  exploit  GPU  computingpower if one is present.  It is built on top of proprietary recon-Fig. 2: A screen shot of the flight simulator.struction technology, basically photogrammetry techniques.  Ifthe framed object is stationary and the photos are in focus, themodel obtained has high accuracy.   The software extracts thebest focused frames and discards the ones that are too similar(details of  this step are better  discussed in Section 4.2).   Forthe experiments, the default parameters settings are used withthe high level focus setting. Moreover, among extracted framesthe  software  selects  the  best  ones,  for  reconstruction,  duringthe processing step. 3DF Zephyr can create and export meshesand point clouds in the most common 3D formats to generatevideo animations, digital terrain models, sections, and contourlines.  It can infer angles, areas and volumes.  3DF Zephyr isa computationally demanding application, especially with highresolution images, but multiple CPU cores and Nvidia CUDAtechnology, if available, can speed up the computation.

# Citations

Please cite Remote3D in your publications if it helps your research.
The following is a [BibTeX](http://www.bibtex.org/) and plaintext reference for our
[Paper](http://).

```
@article{Remote3D2021,
  title={Remote 3D Face Reconstruction by Means of Autonomous Unmanned Aerial Vehicles},
  author={Andrea F. Abate, Luigi De Maio, Riccardo Distasi, Fabio Narducci},
  year={2021},
  institution={Dept. of Computer Science, University of Salerno, Salerno, Italy},
}
```
# License
