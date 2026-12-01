---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

#layout: home
layout: splash
permalink: /

header:
    image: /assets/images/CM_part_holding_header.JPG

gallery_machine:
    -   url: /assets/images/CM_front_left.jpg
        image_path: /assets/images/CM_front_left.jpg
    -   url: /assets/images/CM_front_right.jpg
        image_path: /assets/images/CM_front_right.jpg
    -   url: /assets/images/Patterns.jpg
        image_path: /assets/images/Patterns.jpg
    -   url: /assets/images/CM_pliers.jpg
        image_path: /assets/images/CM_pliers.jpg
    -   url: /assets/images/CM_servo.jpg
        image_path: /assets/images/CM_servo.jpg
    -   url: /assets/images/Lion.jpg
        image_path: /assets/images/Lion.jpg    
    -   url: /assets/images/CM_c_axis.jpg
        image_path: /assets/images/CM_c_axis.jpg
    -   url: /assets/images/CM_gantry_rear.jpg
        image_path: /assets/images/CM_gantry_rear.jpg
    -   url: /assets/images/CM_a-axis.jpg
        image_path: /assets/images/CM_a-axis.jpg
    
gallery_pcb:
    -   url: /assets/images/PCBs.jpg
        image_path: /assets/images/PCBs.jpg
    -   url: /assets/images/PCBs_altium.png
        image_path: /assets/images/PCBs_altium.png
        
gallery_design:
    -   url: /assets/images/Solidworks_ABC.PNG
        image_path: /assets/images/Solidworks_ABC.PNG
    -   url: /assets/images/Solidworks_zoom.PNG
        image_path: /assets/images/Solidworks_zoom.PNG
    -   url: /assets/images/Simplify3D.png
        image_path: /assets/images/Simplify3D.png

gallery_code:
    -   url: /assets/images/PyChain.png
        image_path: /assets/images/PyChain.png
    -   url: /assets/images/UCCNC.png
        image_path: /assets/images/UCCNC.png
    -   url: /assets/images/Macros.PNG
        image_path: /assets/images/Macros.PNG
    
---

## Chainmail CNC

Looking for an offline hobby, I began crafting chainmail art pieces using manual hand tools. That simple creative outlet gradually morphed into an R&D project to automate the process. Through iterative prototyping with 3D-printed mechanisms, hobby CNC motion control, and custom-built PCBAs, I managed to build something I initially thought impossible.

{% include video id="2qYZOtAbZoM" provider="youtube" %}

{% include gallery id="gallery_machine" %}

### PCBAs

Designed in Altium.

{% include gallery id="gallery_pcb" %}

### 3D Design

Designed in SolidWorks. Printed on MakerGear M2 via Simplify3D.

{% include gallery id="gallery_design" %}

### Software

Custom Python GUI to load a project and generate G-code. Modified motion controller front-end, UCCNC, and custom macros, in C#, to parameterize machine motion and simplifies the G-code to one line per ring. 

{% include gallery id="gallery_code" %}

### More?

[► See other projects I have worked on in my professional career. ►](/career/)