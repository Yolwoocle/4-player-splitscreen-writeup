# How I Made This 4 Player Splitscreen Effect
<video controls src="4player_splitscreen.mp4" title="Title"></video>

I've always loved this dynamic splitscreen effect that is not uncommon in co-op games, which I believe was popularized by the LEGO games: 

![alt text](unity_example.gif)
*Image credit: sebheron on GitHub*

One thing I like a lot about this approach is that it makes very easy to tell the direction of other players. There is no need for offscreen indicators or for a minimap because the line's direction and thickness roughly tells this same information. 

Being a big fan of couch multiplayer games, I wondered whether someone had made a 3 or 4 player version. To my surprise, I couldn't find anything online, so with a vague idea of how I'd implement something like this, I decided to open Godot and give it a try.

### Step 0: Voronoi diagrams

The first idea that came to my mind were Voronoi diagrams. The basic idea is to split the space into multiple cells, each cell representing the region closest to a point.

My first implementation was using a Godot shader, with every pixel colored according to the closest point to that pixel.

<video controls src="voronoi_1.mp4" title="Title"></video>

The first issue that I noticed is that you could easily have situations where the screen is unevenly split:

![alt text](voronoi_problem_accessible.png)

Here, Blue takes all the real estate while Green is left fighting for crumbs. No good for a fair video game. So I knew that I had to somehow weight every zone and tweak those weights so that everyone had equal screen space.

Here was my first naive attempt at implementing a weight system. Instead of using classic distance, here's what I do: 

```glsl
distance(points[i], pixel_position) + weights[i]
```
<video controls src="weighted_voronoi_1.mp4" title="Title"></video>

As you can see, just naively adding a weight to the distance also makes the boundaries curved. Not really what I was looking for. 

While interesting-looking, multiplying is also no good:

<video controls src="weighted_voronoi_2.mp4" title="Title"></video>

After some digging, I found that I had to instead use the distance *squared* plus the weight. 

This method is called a "power diagram" or "radical Voronoi tesselation", which sounds way more complicated than what it actually is.

```glsl
distance_squared(points[i], pixel_position) + weights[i];
```
<video controls src="weighted_voronoi_3.mp4" title="Title"></video>

But now that I had done all of this, I realized a major flaw with my approach: if I want to adjust those weights according to the size taken up by the cells, I need to compute this size. But I can't easily read from a shader, which makes this impossible! So I decided to go back to the drawing board.

### Step 1: Slicin' polygons

And by 'back to the drawing board', I should say the 'cutting board', because my next approach involved slicing polygons. I decided that it would make my life easier to leverage Godot's Polygon2D node as well as its extensive built-in polygon operations. Here's what I figured out.

Let's say that we want to create the shape for point 1 on this image:

![alt text](voronoi_cpu_explained_1.png)

Let's start by considering point 2.

If you think about it, the line that goes right through the middle of points 1 and 2 (the bisector) splits the space into two zones: 
- on the top, every point is closer to 2 than to 1.
- on the bottom, every point is closer to 1 than to 2.

![alt text](voronoi_cpu_explained_2.png)

So, we slice our space in two, and only keep the side with the points that are closer to 1.

![alt text](voronoi_cpu_explained_3.png)

Then, we repeat this for point 3, with the shape that we have left. 

This way, we're left with the zone where every point inside is closer to 1 than to 2 or 3.

![alt text](voronoi_cpu_explained_4.png)

And finally, do so for point 4:

![alt text](voronoi_cpu_explained_5.png)

And with that, we have the shape for point 1! Every point in this shape is closer to 1 than to all other points. 

![alt text](voronoi_cpu_explained_6.png)

All that's left is to do the same for the other points. Tada!

![alt text](voronoi_cpu_explained_7.png)

Now, if we want each zone to have a weight assigned to it, we can simply shift the line that we used to split the two shapes. Here's the same example as before, where 1 has a higher weight than 2:

![alt text](voronoi_weighted_cpu_explained_1.png)

My implementation made extensive use of Godot's `Geometry2D` polygon-related functions. I had to do a [workaround](https://github.com/godotengine/godot-proposals/issues/2567#issuecomment-4516066892) to split the polygons, but it was quite straight forward.

And with the Voronoi algorithm done, we can now tackle the most expensive part of this implementation.

### Step 2: Balancing things out

As I mentioned previously, one flaw with this approach is that you could end up with cells with uneven sizes. 

The 