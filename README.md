# YuePing — 2D to 3D Video

Turn a short 2D video into a clip with a sense of depth. YuePing is a browser-based prototype that estimates depth from a single video and uses it to create stereo or motion-parallax effects.

**[Try the converter (Chinese UI)](https://mikes-eye.pages.dev/converter) · [Visit the project site](https://mikes-eye.pages.dev/)**

![Preview of the YuePing video demo](poster.jpg)

## Watch the demos

Compare the [original clip](original.mp4) and its [estimated depth map](depth.mp4) with three ways of showing depth:

| Output | How to view it |
| --- | --- |
| [Red/cyan anaglyph](anaglyph.mp4) | Use red/cyan 3D glasses. |
| [Side-by-side stereo](sbs.mp4) | View the left and right images in a compatible stereo player or headset. |
| [Wiggle parallax](wiggle.mp4) | Watch the alternating viewpoints without special glasses. |

## How it works

```mermaid
flowchart LR
  A[Choose a short video] --> B[Estimate depth in the browser]
  B --> C[Generate alternate viewpoints]
  C --> D[Preview and export with original audio]
```

Depth Anything V2 and ONNX Runtime Web handle depth estimation in the browser. YuePing uses the estimated depth to synthesize alternate views, then lets you preview and export the result with the original audio.

## Prototype limitations

The stereo views are synthesized from estimated depth, not captured with two cameras. Occlusions, fine detail, and fast motion can produce artifacts. Processing speed depends on your device and browser.

## About this repository

This repository is a portfolio showcase. It contains the demo media and documentation, not the converter source code, model weights, account data, or personal files. The showcase does not grant an open-source license for the implementation or the YuePing brand. Third-party components are governed by their own licenses.
