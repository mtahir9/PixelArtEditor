# Pixel Art Editor

A simple pixel art editor built with Python and [pygame-ce](https://pyga.me/).

## Features

- Drawing canvas
- Color palette
- Pencil tool
- Eraser tool
- Canvas reset

## Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/) (recommended)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/mtahir9/PixelArtEditor.git
cd PixelArtEditor
```

Install dependencies and run the editor:

```bash
uv sync
uv run main.py
```

### Without uv

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install "pygame-ce>=2.5.7"
python main.py
```
