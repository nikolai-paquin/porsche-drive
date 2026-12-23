# Sierra Circuit

An independent browser driving demo featuring ten customizable Porsche models.

![Olive 911 in the garage](garage.jpg)

## Play

Drag to orbit, scroll to zoom, and select **Change car** to explore the lineup. Pick a quick build or customize individual parts, then select **Drive** for a time trial, drift run, or free practice.

| Control | Action |
| --- | --- |
| WASD or arrow keys | Drive |
| Space | Handbrake |
| C | Change camera |
| R | Reset car |
| Esc | Pause |

For gamepad controls, use the controller button in the garage. **Save & export** downloads a JSON setup or a 3D model in GLB format. Use JSON to move a build between browsers or devices.

Use a recent desktop browser with WebGL 2 and hardware acceleration. Allow about 78 MB on the first visit and another 35 MB the first time you drive.

## Hosting

The repository root is a static site. GitHub Pages can serve it directly from the root of `main`. For local testing, run `python3 -m http.server 8000 --bind 127.0.0.1` in this folder and open [localhost](http://127.0.0.1:8000/). The loader fetches the assets over HTTP. Keep the four car data files together in `assets/`.

This independent fan project is unaffiliated with Porsche AG. Vehicle shapes, cockpit details, audio and handling are approximations. See [credits and third-party licenses](CREDITS.txt).
