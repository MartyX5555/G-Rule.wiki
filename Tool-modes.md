This page will explain you the modes the G-Rule has.

> [!IMPORTANT]
> Switching to another mode will cause any created point of the previous mode to be deleted.

## Basic 
The basic of all modes. Sets 2 points and you will get the distance and angle between them. **_They are static by default_** (including on props), but they can be attached if you active the **_Attach points to props_** checkbox. The whole point of this is giving the freedom to measure from any position, or with the aid of smartsnap or other snap tool.

## Basic - Snap to prop
Similar to the Basic mode, but this one is equipped with a grid alignment, that works similarly to PA snapping (Precision Aligment). **The alignment only works with Entities**, leaving the world to work like the basic.

## HitPlane - between 2 walls
This mode creates a backtrace thats **perpendicular to** the surface you applied the Point, then this backtrace hits the potential solid it finds, returning the distance and angle between the HitPos and the HitPlane. This is the right tool to measure the space between walls (the reason of its name), but you can also measure other areas like the map length.

## Entity to Entity
A mode made before basic modes had attachment capacities to props. Its applied similarly to the basics one, but **the points are the entites you choose**, making the distance/angle to be updated as they move. The points are **centered**

## HitPlane - Normalized Rect
This works like the between 2 walls, but you can define the magnitude (distance) based on how distant your point is, according to the internal vector axis of the normalized trace the first point creates, making possible to measure thickness of walls or props. 

> [!TIP]
> Although you could measure the distance between 2 walls with this, its recommended to use the right one because its faster.


## Space Mode
This creates a point, that can be either a fixed position in the world (i mean, map) or located at zero position (vector(0,0,0)), calculating distance/angle between that and YOU. This helps since in maps like multiverse, you cannot put points due to map pushing source to limit (traces are broken), making that measuring the map with you and the center or some place a viable way to workaround this, however, if you need to measure specific places of a big map, you can use manual controls to put the points without the need of a trace.

> [!TIP]
> A good practice is setting the zero point within the spawn before going at million kilometers away, due to the traces failing to hit beyond a point. If far away and unable to go back, write 'kill' in console
