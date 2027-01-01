# Flicc Pilot — Agentic AI Photography Assistant

Flicc Pilot is a real-time AI photography assistant that uses computer vision and computational photography to help users achieve their creative intentions without requiring professional camera equipment.

The project explores how an autonomous AI agent can analyze a scene, select appropriate virtual camera settings, apply computational adjustments, and continuously evaluate its results.

## Features

### Manual Mode
- Simulated aperture and depth of field
- Background blur and subject isolation
- Exposure and brightness adjustment
- ISO noise simulation
- White balance and color correction
- Motion blur simulation

### Autonomous AI Mode
- Interpret natural language photography instructions
- Analyze lighting, composition, depth, and subject positioning
- Independently select and execute image-processing tools
- Evaluate and refine adjustments through a continuous feedback loop
- Provide real-time photography guidance

## Mathematical Foundations

- Linear algebra and matrix operations
- Image convolution and Gaussian filtering
- Vector representations and spatial relationships
- Geometric transformations
- Image segmentation and depth estimation

## Tech Stack

- **Python** — Computer vision and image processing
- **OpenCV** — Computational photography
- **NumPy** — Matrix and numerical operations
- **MediaPipe** — Subject detection and segmentation
- **Depth Anything V2** — Monocular depth estimation
- **Multimodal AI** — Agent reasoning and tool selection
- **FastAPI** — Backend
- **React and TypeScript** — Interactive camera interface

## Future Development

Explore integration with wearable devices, including Meta smart glasses, to enable hands-free, context-aware photography assistance. The initial prototype will use a standard webcam and computationally simulate camera settings rather than physically modify camera hardware. 