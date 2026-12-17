# CS 330 | Computational Graphics and Visualization

**Jorge Teran · Southern New Hampshire University**

I built a 3D computer workstation in C++ and OpenGL. You can move around the desk, look behind the monitor, and switch between perspective and orthographic views to inspect the keyboard, mouse, and stand.

## Project files

- [3D workstation scene](CS330_3D_Scene.zip) — Visual Studio solution, source code, shaders, textures, libraries, and Windows executable.
- [Design decisions](Jorge_Teran_CS330_Design_Decisions.docx) — My reasoning behind the layout, materials, lighting, and camera controls.

## How do I approach designing software?

I start with what someone should be able to do. For this scene, I wanted someone sitting at the desk to be able to reach the keyboard and mouse comfortably. I used the desktop as a height reference and centered the keyboard in front of the monitor. Moving the camera to the side helped me judge how far the screen sat in front of its frame, a detail that was hard to see head-on.

I learned to decide which details needed their own geometry. Three rows of raised keys and a wider space bar made the keyboard recognizable without lettering every key. I would use that same approach on future projects by testing a simple model from several angles before spending time on surface details.

## How do I approach developing programs?

My first milestones focused on getting individual shapes in the right place. As the scene grew, I started looking for patterns in the code. The keyboard was a good example. I wrote a `drawBox` helper inside `RenderScene()` and used two loops to position 36 keycaps. That let me adjust the spacing for an entire row by changing one value.

I also started using the camera as a testing tool. I could slow down near the mouse wheel, check its alignment, and then pull back to see how it looked next to the keyboard. By the final milestone, I was checking how each change affected the whole workstation.

## How can computer science help me reach my goals?

Seeing a change in a transformation matrix move an object on screen helped me connect linear algebra to programming. In future coursework, I want to build on that connection by learning how to turn a mouse click into a selection in 3D space.

As a Navy biomedical equipment technician, I can see a practical use for that skill. I would like to build a training model where a technician could rotate a device, select a component, and see how it connects to nearby parts. I would start with a removable cover and the components underneath it so a trainee could practice identifying them before working on the equipment.
