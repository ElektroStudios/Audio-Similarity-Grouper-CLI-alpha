# Audio Similarity Grouper — CLI (Alpha)

> [!IMPORTANT]
> This repository contains an early alpha, command-line version of [Audio Similarity Grouper](https://github.com/ElektroStudios/Audio-Similarity-Grouper), written in Python. It is preserved here for historical reference and source code archival purposes only. For the complete application, visit the [main project repository](https://github.com/ElektroStudios/Audio-Similarity-Grouper).

## Overview

The script groups music files by acoustic similarity rather than relying on genre tags or other metadata. It extracts audio embeddings using Google's YAMNet model and applies K-Means clustering to organize tracks into separate folders.

- Configurable audio sampling, silence trimming and RMS normalization.
- Persistent SQLite cache for previously extracted audio embeddings.
- Manual cluster count or automatic estimation using silhouette scores.
- Interactive console menu for analysis, clustering, copying and cache statistics.
- Supports MP3, FLAC, WAV, M4A, OGG, WMA and AAC files.

## Usage

The original script is available at [Source/group_music_by_acoustic_similarity.py](Source/group_music_by_acoustic_similarity.py).

1. Install Python and FFmpeg. Use a Python environment compatible with TensorFlow (the script requires Python 3.10 or later syntax).
2. Edit the configuration section at the top of the script, particularly `INPUT_DIR`, `OUTPUT_DIR` and `FFMPEG_PATH`, to match your local environment.
3. Run the script from the repository root:

   ```shell
   python Source/group_music_by_acoustic_similarity.py
   ```

The script automatically upgrades pip and setuptools, installs missing Python dependencies (NumPy, librosa, SoundFile, scikit-learn, TensorFlow and KaggleHub), and downloads the YAMNet model when needed. A dedicated virtual environment is recommended.

This is an experimental snapshot. No packaged releases are planned for this repository.

## License

Licensed under the [Apache License 2.0](LICENSE).
