This repository is a port of [legged_gym](https://github.com/leggedrobotics/legged_gym) from the good folk over at RSL, with some significant refactoring.

# Requirements

- Ubuntu 20.04 or 22.04
- NVidia drivers, ideally with CUDA 12 or higher
- **Python 3.8** A virtual environment is highly recommended; if you don't have a favorite, Anaconda is the easiest to get started with.
- Download and extract [Isaac Gym Preview 4](https://developer.nvidia.com/isaac-gym)
- Clone this repo

# Install
Run the following:

```bash
cd <gpugym_location>
pip install -r requirements.txt
pip install -e <issacgym_location>/python
pip install -e .
pre-commit install
```

We use [Ruff](https://github.com/astral-sh/ruff) to enforce style and consistency, and [pre-commit](https://pre-commit.com/) to enforce ruff. Feel free to omit the last line if you don't intend to make PRs, and don't care about style and consistency.