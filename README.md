# clear-view-camera

Live camera page that reduces fog and haze in real time.

**[Try the live demo](https://atharvkhanna.github.io/clear-view-camera/)** and allow the camera when asked.

**For education only. Do not use it for driving or any other safety decision.**

## Features

- Full-screen live camera with one-tap filters: Light fog, Fog, Dense fog, Night fog, Smog and Rain mist
- Compare view with a divider you can drag between the original and filtered picture
- Swipe, or use the left and right arrow keys, to change filter
- Switch between front and back cameras when the device has both
- The camera picture is processed on your device and is not uploaded

## Run it

Everything is in `index.html`, with nothing to install. Browsers only allow the camera on a secure page, so open it over `https://` or from a local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` and allow the camera.

You need a browser with WebGL 2, such as a recent Chrome, Edge, Firefox or Safari.

On iPhone, use Share, then Add to Home Screen, to hide the browser bars.

## How it works

Each camera frame is processed mostly on the graphics chip. The main parts are:

1. **Estimate the fog colour** from the haziest parts of the picture.
2. **Estimate how thick the fog is** at each point, using the darkest colour value nearby (the dark channel method).
3. **Remove the fog** and bring back contrast and colour.
4. **Reduce noise** by averaging the still areas over several frames.
5. **Adjust local contrast** so dark and bright areas both stay visible.

## Limits

The filter can only strengthen detail that the camera still picks up. It cannot show objects that are completely hidden by fog.
