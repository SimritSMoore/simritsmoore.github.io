---
layout: post
title: Energy Harvesting Using Fluid-Induced Oscillation
description:  This project was my dissertation for my Bachelors. Its aim was to assess whether a 2 DOF system could harvest more energy compared to its 1 DOF counterpart.
skills: 
  - Design
  - CAD (Autodesk Fusion 360)
  - FEA (ANSYS)
  - Testing 
  - Data Analysis (MATLAB)

main-image: /project2.jpg
---

---
##  What I did 
- Design: Worked on a test rig and energy harvesters for both a 1 and 2 DOF system.
- CAE: Created CAD models for the designs, and conducted FEA to assess its performance before proceeding with manufacturing.
- Experimentation: Tested the rig and harvesters in a wind tunnel and analysed the results.
## Results and Media 
Brief description of project (how the harvester works and what its made of, i.e. explain transverse galloping and bluff bodies etc). This field of research is fluid induced oscillations which is when the fluid stream acts on a body and causes oscillations which induces strain in the mechanical structure. This strain can be used to harvest energy by adding a piezoelectric sheet to the structure. This project focussed on a type of oscillation known as tranverse galloping which was achieved with a thin aluminium cantilever beam and square bluff bodies. The wind hits the bluff bodies and causes transverse oscillations. Below are the images of the 1 DOF and 2 DOF setup respectively:
{% include image-gallery.html images="1 DOF Setup.jpg" height="400" %} 
place the images in project folder/images then update the file path. 
{% include image-gallery.html images="2 DOF Setup.jpg" height="400" %} 
place the images in project folder/images then update the file path. 

Both harvesters were tested in a wind tunnel over a range of velocities and 3 different resistors to see how the performance of both vary with the conditions. The key findings were:
- The 2 DOF system harvested significantly more energy than the 1 DOF harvester.
- This could be down to multiple reasons such as the longer beam resulting in greater mechanical strain in the piezo.
- There was also the presence of 2nd mode of transverse oscillation found in the results which would have increased strain as well which increases energy harvested.

Below are the videos of the 2 harvesters in action:
{% comment %} Local video: place '1 DOF transverse galloping video.mp4' in this project folder (same directory as index.md) {% endcomment %}
{% include video-gallery.html videos="1 DOF transverse galloping video.mp4" height="400" controls="true" autoplay="false" %}
{% comment %} Local video: place '2 DOF transverse galloping video.mp4' in this project folder (same directory as index.md) {% endcomment %}
{% include video-gallery.html videos="2 DOF transverse galloping video.mp4" height="400" controls="true" autoplay="false" %}

The full dissertation report can be found here.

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
{% include youtube-video.html id="MhVw-MHGv4s" autoplay= "false"%}
{% include youtube-video.html id="XGC31lmdS6s" autoplay = "true" %}

you can also set up custom size by specifying the width (the aspect ratio has been set to 16/9). The default size is 560 pixels x 315 pixels.  

The width of the video below. Regardless of initial width, all the videos is responsive and will fit within the smaller screen.
{% include youtube-video.html id="tGCdLEQzde0" autoplay = "false" width= "900px" %}  

<br>

## Summary
- Successfully tested the energy harvesters and found that the 2 DOF system has significant potential in improving the amount of energy harvested from fluid-induced oscillations.
- I developed skills in design, CAD, FEA, testing, and data analysis whilst contributing to this field of research.
- Future work could include experimenting over a larger range of velocities and a greater number of resistors.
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


