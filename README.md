# Impossible Furniture

**Jiachen LI · DfPI Skills 2026/27**

A chair becomes a record of a day. Found chair photographs are cut into fragments and recombined; the collage is reconstructed as a coloured 3D object. A personal description suggests a layered soundscape and an editable mood palette. Sound reshapes the chair and disperses its surface into particles. The user can paint, choose a viewpoint and freeze an outcome into the archive.

## Submission contents

- `Jiachen-LI-Impossible-Furniture-Code.zip`: complete interface, Python services, original collection/processing scripts, cleared workshop notebook, adapted gallery source and patched TripoSR source.
- OneDrive `Jiachen-LI`: dataset and results package. Extract its contents into the project root alongside these scripts. `manifest.json` records file sizes and SHA-256 hashes.
- The film and methodology PDF are separate submission items; they are not included in this source snapshot.

## Process

1. Collect chair photographs and retain source metadata; curate silhouettes to reduce repetitive forms.
2. Search the catalogue with CLIP and title/designer matches; segment image fragments using SAM.
3. Arrange, scale and rotate fragments in the collage interface; save a transparent image.
4. Reconstruct the complete collage with TripoSR. This estimates unseen surfaces; it is not an exact manufacturing model. Optionally import the GLB into Blender through MCP.
5. Match a description to concrete sound contexts and editable mood profiles. Mix several recordings with adjustable proportions; analyse the mixed waveform with YAMNet and frequency measurements.
6. Translate the sound into deformation and particle movement. Colour and mood associations are design rules, not objective emotion recognition. Paint directly on the solid surface.
7. Freeze the current form and chosen camera. Save the transparent preview, geometry, sound recipe and narrative. Browse and reopen outcomes in the archive.

## Local setup

This is a local research prototype, not a static hosted website. The browser needs the local Python services and model checkpoints. The original workstation uses Windows, Python 3.13 for the interface and analysis, Python 3.11 in `reconstruction/.venv` for TripoSR/E5, and Blender with the MCP bridge on port 9876.

1. Extract code and the OneDrive dataset into the same project directory.
2. Create a main Python environment and install `requirements.txt`. Dependency versions may need resolving for your OS/GPU; this source snapshot has been syntax-checked, not tested as a fresh installation on another computer.
3. Create the separate reconstruction environment at `reconstruction/.venv`. Install PyTorch for your system and the dependencies in `reconstruction/TripoSR/requirements.txt` (including torchmcubes).
4. Download the model checkpoints listed below to the expected local directories. Large checkpoints and installed environments are intentionally excluded.
5. Install and start the compatible Blender MCP bridge. Put `blender-mcp` on PATH, or set `BLENDER_MCP_COMMAND` to its executable. Set `BLENDER_MCP_PYTHON` if the MCP SDK is in another Python environment. The client uses the bridge tools `get_objects_summary` and `execute_blender_code`; tool names must match your installed bridge.
6. Run each service from the project root in a separate terminal:

```text
python chair_search.py --port 8770
python reconstruction_service.py
python archive_service.py
python archive_trash_service.py
python sound_lab_service.py
reconstruction\.venv\Scripts\python.exe listening_semantics.py
```

Open http://127.0.0.1:8770/. Services use ports 8770–8775. The data-collection scripts under `scripts/data_collection/` are retained as used during development; some contain original workstation paths and require adapting their output directories before rerunning.

## Model and source attribution

- CLIP: https://huggingface.co/openai/clip-vit-base-patch16 → `models/clip-vit-base-patch16`.
- SAM checkpoint used through Ultralytics → `models/sam_b.pt`.
- TripoSR: https://github.com/VAST-AI-Research/TripoSR and https://huggingface.co/stabilityai/TripoSR → `reconstruction/models/TripoSR` (consult `reconstruction_service.py` for the exact expected paths). The included source has local memory/loading changes; upstream licence is retained.
- DINO configuration: https://huggingface.co/facebook/dino-vitb16 → `reconstruction/models/dino-vitb16`.
- Multilingual E5: https://huggingface.co/intfloat/multilingual-e5-small → `sound_lab/models/multilingual-e5-small`.
- YAMNet ONNX: https://huggingface.co/mydubber-org/yamnet-onnx → `sound_lab/models/yamnet.onnx`, with `yamnet_class_map.csv`.
- Sound collection includes ESC-50 recordings: https://github.com/karolpiczak/ESC-50. Original recording attribution and licence information are retained in the dataset catalogue and `ESC50_LICENSE`.
- Collected environment imagery is retained as process material with source metadata; the current lab uses a floating studio environment.
- Glass gallery adapted from https://github.com/siyuhuh/kinetic-gallery-demo. Original author: siyuhuh. Source credit and Three.js licence are retained.

Scraped images, recordings and third-party software remain subject to their original licences. This submission does not grant new rights to third-party material. See the dataset catalogues for original links. AI weights are downloaded from their respective providers, not redistributed here.
