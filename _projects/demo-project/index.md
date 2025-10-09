---
layout: post
title: Autonomous Fire-Fighting Robot
description:  This group project was my Capstone project for my Masters. It involved designing and creating a robot that detected fire and autonomously navigated towards it. The robot then used a trigger and aiming mechanism to extinguish the fire.
skills: 
  - CAD (Autodesk Fusion 360)
  - Design
  - Testing
  - Teamwork and managing a team

main-image: /Robot Render 5.png
---

---
##  What I did 
- Design: Worked on the movement system, including wheels, drivetrain, and chassis.
- CAD: Created the CAD models for the movement system and chassis integration.
- Team Lead: Led the team and was responsible for managing project milestones and external engagement with the London Fire Brigade.
## Results and Media 
The robot's two main functions, autonomous movement and extinguishing are controlled by the Raspberry Pi. The movement system consists of a 6 wheel chassis design which makes use of motors and skid steering to navigate. The navigation is achieved by using a LiDAR sensor which can scan the environment and then use a pathfinding algorithm. The robot detects the fire with a stereo depth camera and a thermal camera pinpointing exactly where the fire is. The aiming mechanism then receives these coordinates and uses servo motors to aim the extinguisher pipe in the right direction. Once the pipe is correctly aligned, the trigger mechanism is activated which utilises a linear actuator to release the powder and extinguish the fire. Below are the images of the final CAD model and the final prototype respectively:
{% include image-gallery.html images="Robot Render 5.png" height="400" %}
This video is an animation of how all the components of the robot come together which I produced using Autodesk Fusion 360 and editing software:
{% include youtube-video.html id="WZ2uvfN_pgA" autoplay= "false"%}
The robot was able to autonomously navigate using skid steering as well as identify and extinguish a fire. The videos below show the robot in action:
Skid Steering:
{% include youtube-video.html id="Bu_sRruSHeM" autoplay= "false"%}
Extinguishing the fire:
{% include youtube-video.html id="SeUXpkcN8DI" autoplay= "false"%}

## Summary
- A fully functional autonomous fire-fighting robot was successfully created.
- I developed skills in CAD, design, testing, and leadership skills.
- Future work could include making the robot fully fireproof, adding stair-climbing capabilities, as well as testing the robot at the Fire Capita's facilities.
---

