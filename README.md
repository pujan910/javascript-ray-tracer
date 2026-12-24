# JavaScript Ray Tracer

📅 **Spring 2024** (class project) · tidied for GitHub in December 2026

A ray tracer that draws 3D scenes in the browser, one pixel at a time, with no graphics library. It handles spheres, planes, shadows and mirror reflections.

![Ten reflective marbles on a mirrored floor](images/marbles.png)

## How it works

For every pixel, the program shoots a ray from the camera into the scene.

1. **Find what the ray hits.** It solves the sphere and plane equations and keeps the closest hit.
2. **Check for shadows.** It sends a second ray toward each light. If something is in the way, that light is skipped.
3. **Work out the color.** It adds ambient, diffuse and specular light (Blinn-Phong shading).
4. **Follow reflections.** It bounces a new ray off the surface and repeats, up to 5 times.

| Ambient only | Diffuse only | Everything, with reflections |
|---|---|---|
| ![Ambient](images/ambient.png) | ![Diffuse](images/diffuse.png) | ![Full render](images/snowmen.png) |

## Run it

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>. Pick a scene, switch each kind of light on or off, and change how many times light bounces. You can also load your own scene as a JSON file. Use the ones in [`scenes/`](scenes) as a guide.

## Files

| File | What it does |
|---|---|
| `raytracer.js` | Ray hits, shadows, shading, reflections and the render loop |
| `utils.js` | Vector math helpers |
| `scenes/` | Example scenes |

## Credits

Started as an assignment in CS 425 (Computer Graphics) at the University of Illinois Chicago. The course supplied the page layout, `utils.js` and the outline of `raytracer.js`. I wrote the ray-object hits, normals, shading, shadows and reflections.
