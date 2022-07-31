# Custom Level Grounds

This guide will provide steps for making a very simple level as a sector inside an existing level (Greece).

Note that a level consists of two types of models:
 1. the rendered geometry which is used to display the level.
 2. the collision model, the "Grounds", which is a simplified model that is used for collision with the heroes, enemies. Basically it defines where players and other entities in the game can stand and walk on.

This way, the rendered model can have as many details without impacting performance on collision. It also makes the collision more stable and less buggy.

Here we will mainly focus on the Grounds (the collision model). Making the rendered geometry is much more straightforward.


## Pre-requisites
 - You have some basic knowledge on 3D modelling.


## Part 1 - Understanding Grounds

Before we start making our own levels, let's first take a look at some existing level from the game and learn how the developers made them.

It is possible to visualize the Grounds in the editor. For this, load a level, then in the Main window, tick the **Grounds** checkbox. In the following screenshot are the Grounds from Greece:

![](images/Grounds1.png)

Click on any Ground to select it, which will mark it as green. Notice how the grounds are splitted into multiple ones.

When unselected, the gray faces are the triangles where you can stand and walk, and the blue faces are walls, which prevent the heroes to pass through. They often extend vertically from the outer bounds of the ground triangles.

You can also see the Grounds' bounding boxes by ticking the **Ground bounds** checkbox. These bounding boxes are used to check if the hero is inside the ground before checking collisions with every triangle, which can save a lot of processing time.

In the toolbar, click the **Grounds** icon (in the General group) to open the **Grounds** window. At the left is a list of all grounds, grouped by sector, and at the right are the properties of the selected (green) ground.

The properties of a ground define what happens when you stand on it. The following flags apply to XXL 1:
 - **Walkable** means the hero can walk on it (it is enabled). This should always be set.
 - **Bouncing** means it will make the hero jump like a trampoline.
 - **Slide** makes it sliding.
 - **Hurt** makes the hero lose health (like fire).
 - **Death** instantly kills the hero (like a death trap).
 - **Water** gives a water plane whose height is defined in the **Parameter** value. If deep enough, the hero can swim.

You can try changing some of the flags, save, then test the level and see what happens next :)

Note that the properties are per Ground, not per triangle. That means, when designing grounds, you will always need to separate triangles from a ground to a new one if you would like to apply new properties to them without affecting the entire ground.


## Part 2 - Grounds Design

Now we can start designing the Grounds.

For this, use any 3D modelling software, such as Blender, and design the grounds, which you will later export in OBJ format and import it to the editor.

Note that in Kal, the Grounds consist of:
 - vertices
 - triangles formed from the vertices, defining where the hero can walk on
 - walls: quads formed from two vertices for the base then extended vertically, prevents heroes to pass through
 - infinite walls: same as (finite) walls but extended vertically infinitely

Due to this, there are constraints in how you can make walls in Kal:
 - they have to be quads,
 - they have to be exactly vertical, meaning they have to be parallel to the height axis. If not, the game will fail to collide entities with it,
 - the edges from bottom to top are also parallel to the height axis (e.g. you take a vertex from the base and you have to extrude it on the height axis).

Here are some figures illustrating the constraints:

The walls vertical edges need to be parallel to the height (Y) axis. Note that the vertical edges can still have different lengths.

![](images/GroundsWallVert.svg)

Each vertical edge are either both extended from the base to the top, or both from the base to the bottom, but not one to the top and the other to the bottom and vice versa:

![](images/GroundsWallDir.svg)

All the contraints on the wall kind of limits the way you construct them. However, it is possible to be creative and use tricks to get around them. For example, to get a wall shaped as a right triangle, you can approximate it with a quad that has a very small vertical edge, as shown in the following figure:

![](images/GroundsTriApprox.svg)

<!-- 
The game first checks the collision with the Ground's bounding box, and if it collides, then it checks collision with the triangles and walls. This allows better performance. Hence why a level consists of multiple Ground objects.

Additionally, every Ground has some flags telling its properties, such as Water, Bouncing, Sliding, Hurting, Death, etc. Note that the flag is per Ground object, not per triangle, thus if you have some Ground and want to apply a property to some of its triangles but not all, then you have to separate these triangles into a new Ground and apply the property to the new Ground. -->

Tip: Prefer few big triangles over too many small triangles if possible.


