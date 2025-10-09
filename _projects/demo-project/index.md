---
layout: post
title: Autonomous Fire-Fighting Robot
description:  This group project was my Capstone project for my Masters. It involved designing and creating a robot that detected fire and autonomously navigated towards it. The robot then used a trigger and aiming mechanism to extinguish the fire.
skills: 
  - CAD (Autodesk Fusion 360)
  - Design
  - Testing
  - Teamwork and managing a team

main-image: /project2.jpg
---

---
##  What I did 
- Design: Worked on the movement system, including wheels, drivetrain, and chassis.
- CAD: Created the CAD models for the movement system and chassis integration.
- Team Lead: Led the team and was responsible for managing project milestones and external engagement with the London Fire Brigade.
## Results and Media 
The robot's two main functions, autonomous movement and extinguishing are controlled by the Raspberry Pi. The movement system consists of a 6 wheel chassis design which makes use of motors and skid steering to navigate. The navigation is achieved by using a LiDAR sensor which can scan the environment and then use a pathfinding algorithm. The robot detects the fire with a stereo depth camera and a thermal camera pinpointing exactly where the fire is. The aiming mechanism then receives these coordinates and uses servo motors to aim the extinguisher pipe in the right direction. Once the pipe is correctly aligned, the trigger mechanism is activated which utilises a linear actuator to release the powder and extinguish the fire. Below are the images of the final CAD model and the final prototype respectively:
(Cad model pic here)
This video is an animation of how all the components of the robot come together which I produced using Autodesk Fusion 360 and editing software:
{% include youtube-video.html id="WZ2uvfN_pgA" autoplay= "false"%}
The robot was able to autonomously navigate using skid steering as well as identify and extinguish a fire. The videos below show the robot in action:
Skid Steering:
{% include youtube-video.html id="Bu_sRruSHeM" autoplay= "false"%}
Extinguishing the fire:
{% include youtube-video.html id="SeUXpkcN8DI" autoplay= "false"%}

## Embedding images 
### External images
{% include image-gallery.html images="https://live.staticflickr.com/65535/52821641477_d397e56bc4_k.jpg, https://live.staticflickr.com/65535/52822650673_f074b20d90_k.jpg" height="400"%}
<span style="font-size: 10px">"Starship Test Flight Mission" from https://www.flickr.com/photos/spacex/52821641477/</span>  
You can put in multiple entries. All images will be at a fixed height in the same row. With smaller window, they will switch to columns.  

### Embeed images
{% include image-gallery.html images="project2.jpg" height="400" %} 
place the images in project folder/images then update the file path.   


## Embedding youtube video
The second video has the autoplay on. copy and paste the 11-digit id found in the url link. <br>
*Example* : https://www.youtube.com/watch?v={**MhVw-MHGv4s**}&ab_channel=engineerguy
{% include youtube-video.html id="SeUXpkcN8DI" autoplay= "false"%}
{% include youtube-video.html id="XGC31lmdS6s" autoplay = "true" %}

you can also set up custom size by specifying the width (the aspect ratio has been set to 16/9). The default size is 560 pixels x 315 pixels.  

The width of the video below. Regardless of initial width, all the videos is responsive and will fit within the smaller screen.
{% include youtube-video.html id="tGCdLEQzde0" autoplay = "false" width= "900px" %}  

<br>

## Summary
- A fully functional autonomous fire-fighting robot was successfully created.
- I developed skills in CAD, design, testing, and leadership skills.
- Future work could include making the robot fully fireproof, adding stair-climbing capabilities, as well as testing the robot at the Fire Capita's facilities.
---

## Starting a new line
leave two spaces "  " at the end or enter <br>

## Adding bold text
this is how you input **bold text**

## Adding italic text
Italicized text is the *cat's meow*.

## Adding ordered list
1. First item
2. Second item
3. Third item
4. Fourth item

## Adding unordered list
- First item
- Second item
- Third item
- Fourth item

## Adding code block
```ruby
def hello_world
  puts "Hello, World!"
end
```

```python
def start()
  print("time to start!")
```

```javascript
let x = 1;
if (x === 1) {
  let x = 2;
  console.log(x);
}
console.log(x);

```

## Adding external links
[Wikipedia](https://en.wikipedia.org)


## Adding block quote
> A blockquote would look great if you need to highlight something


## Adding table 

| Header 1 | Header 2 |
|----------|----------|
| Row 1, Col 1 | Row 1, Col 2 |
| Row 2, Col 1 | Row 2, Col 2 |

make sure to leave aline betwen the table and the header


