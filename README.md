# Auto Annotator & Validator

A computer-vision toolkit for generating and reviewing scene-text annotations with EAST (Efficient and Accurate Scene Text detection). The project explores using model predictions to assist dataset preparation and identify problematic labels before training.

## Components

| File | Purpose |
| --- | --- |
| [main.py](main.py) | Dataset discovery and CLI dispatch |
| [east_main.py](east_main.py) | EAST annotation and validation entry points |
| [east_invoke.py](east_invoke.py) | Model invocation |
| [east_visualize.py](east_visualize.py) | Visualization helpers |
| [constant.py](constant.py) | Checkpoint location |
| [east/](east/) | EAST network, data utilities and native NMS extension |

## Usage

This is a historical Python/TensorFlow computer-vision project. It requires a compatible legacy TensorFlow/OpenCV environment, the EAST checkpoint under `trained_models/east`, and a working native LANMS build. Checkpoint files and a reproducible dependency lock are not included.

Place JPEG images in a dataset directory, then try:

```bash
python main.py --option A --dataset ./my_dataset --mode 0
```

Validation is intended to compare images with their text annotation files. The current CLI passes an argument list that does not match the validator signature; fix that mismatch before using validation. Training and other detector modes are incomplete.

## Status

Research prototype, not a production annotation service. Modern Python/TensorFlow compatibility and end-to-end accuracy have not been verified. Start with the EAST path, inspect the source, and work on a copy of your dataset.

See [LICENSE](LICENSE) and the separate [EAST license](east/LICENSE).
