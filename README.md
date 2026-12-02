# Audio Similarity Grouper — CLI (Alpha)

> [!IMPORTANT]
> This repository is archived and no longer maintained. It contains an early Python CLI prototype of [Audio Similarity Grouper](https://github.com/ElektroStudios/Audio-Similarity-Grouper), preserved for historical reference only.
>
> No further updates, bug fixes or technical support will be provided.

## Overview

Groups audio files by acoustic similarity using Google's YAMNet audio embeddings and K-Means clustering, independently of genre tags. Extracted embeddings are stored in a persistent SQLite cache for subsequent clustering runs.

## Requirements

- Python 3.10 or later, in an environment compatible with TensorFlow.
- FFmpeg.
- Internet access for dependency installation and the initial YAMNet model download.

The script upgrades `pip` and `setuptools` and installs missing dependencies automatically: NumPy, librosa, SoundFile, scikit-learn, TensorFlow and KaggleHub. A dedicated Python virtual environment is recommended.

## Configuration

Open [group_music_by_acoustic_similarity.py](Source/group_music_by_acoustic_similarity.py) and edit the `CONFIGURATION` section near the top of the file before running it. Settings are defined directly in the script, not through command-line arguments.

### Paths

At minimum, replace the original input, output and FFmpeg paths with your own. For example:

```python
INPUT_DIR = r"D:\Music"
OUTPUT_DIR = r"D:\Grouped Music"
CACHE_DB_PATH = str(Path(__file__).resolve().parent / "yamnet_embeddings_cache.db")
CACHE_CONFIG_PATH = str(Path(CACHE_DB_PATH).with_suffix(".config.json"))
FFMPEG_PATH = r"C:\Program Files\FFMpeg\ffmpeg.exe"
```

| Setting | Description |
| --- | --- |
| `INPUT_DIR` | Existing directory containing the audio collection. |
| `OUTPUT_DIR` | Destination directory for grouped copies. Prefer a location outside the input directory to avoid scanning previously copied tracks. |
| `CACHE_DB_PATH` | SQLite database containing extracted audio embeddings. Defaults to a file beside the script. |
| `CACHE_CONFIG_PATH` | JSON sidecar recording the analysis settings associated with the database. Derived from the database path by default. |
| `FFMPEG_PATH` | Full path to the FFmpeg executable; must point to an existing file. |

### Audio analysis parameters

Changing these settings requires resetting the embedding cache.

| Setting | Default | Description |
| --- | --- | --- |
| `SAMPLE_DURATION_SEC` | `180` | Duration in seconds to analyze from the center of each track. `0` analyzes the entire track. |
| `TRIM_SILENCE_TOP_DB` | `40` | Silence trimming threshold in dB below the peak. `0` disables trimming. |
| `ENABLE_RMS_NORMALIZATION` | `True` | Enables ReplayGain-style gated RMS loudness normalization. |

The script checks the saved analysis configuration at startup and prompts before resetting an incompatible cache. Do not manually edit the generated configuration JSON to bypass this check.

### Runtime and clustering parameters

These settings can be changed without resetting the embedding cache.

| Setting | Default | Description |
| --- | --- | --- |
| `DEFAULT_NUM_CLUSTERS` | `10` | Default number of output groups. |
| `USE_L2_NORMALIZATION` | `False` | `False` uses StandardScaler (z-score); `True` uses L2 unit normalization. |
| `AUTO_K_USE_FULL_KMEANS` | `True` | Uses full K-Means for automatic cluster-count evaluation. `False` uses faster MiniBatchKMeans. |
| `AUTO_K_MIN` | `10` | Default minimum candidate cluster count. |
| `AUTO_K_MAX` | `20` | Default maximum candidate cluster count. |
| `AUTO_K_STEP` | `1` | Default increment between candidate cluster counts. |
| `AUTO_K_N_INIT` | `10` | Number of K-Means initializations per candidate when full K-Means is enabled. |
| `AUTO_K_BATCH_SIZE` | `2048` | MiniBatchKMeans batch size when full K-Means is disabled. |
| `AUTO_K_SAMPLE_SIZE` | `10000` | Maximum number of tracks sampled for silhouette scoring. `0` evaluates all tracks. |
| `DECODE_WORKERS` | `4` | Number of audio decoding workers. Use `1` for sequential decoding; lower values may suit mechanical drives. |
| `COMMIT_BATCH_SIZE` | `100` | Number of tracks between SQLite progress commits. |
| `RECURSIVE_SEARCH` | `True` | Includes input subdirectories. `False` scans only the top-level directory. |
| `AUDIO_EXTENSIONS` | `.mp3`, `.flac`, `.wav`, `.m4a`, `.ogg`, `.wma`, `.aac` | File extensions eligible for scanning. |
| `DB_KEY_COLLISION_POLICY` | `"disambiguate_size"` | Cache-key collision handling (see below). |
| `OUTPUT_COLLISION_POLICY` | `"rename"` | Output folder and file collision handling (see below). |

#### Cache-key collision policy

- `"skip"`: keeps the first track associated with a normalized filename key and skips colliding tracks.
- `"disambiguate_size"`: appends a file-size suffix to disambiguate colliding keys. This is not content hashing.

#### Output collision policy

- `"rename"`: creates a new numbered run directory if the requested run directory exists.
- `"skip"`: reuses the run directory and skips existing destination files.
- `"overwrite"`: reuses the run directory and replaces existing destination files with matching names.

Audio filenames are never renamed. With `"rename"` or `"skip"`, identical destination filenames within a cluster are skipped.

## Usage

After configuring the script, run the following command from the repository root:

```shell
python Source/group_music_by_acoustic_similarity.py
```

The script scans the configured input directory and displays an interactive console menu:

| Option | Action |
| --- | --- |
| `1` | All-in-One: analyze pending tracks, then group and copy them. |
| `2` | Analyze Songs: extract and cache embeddings without copying files. |
| `3` | Group & Copy: cluster tracks using saved embeddings and copy them into output folders. |
| `4` | View Analysis Progress: display cached and pending track counts. |
| `5` | Find Optimal Folders: evaluate candidate cluster counts using cached embeddings and silhouette scores, without copying files. |
| `0` | Exit. |

For a first run, select `1`. Enter the desired number of groups (at least two), press Enter to use the configured default, or type `auto` to estimate an appropriate number of clusters. In Auto-K mode, enter the candidate range and step, then accept the recommended cluster count or specify your own.

Alternatively, use option `2` to analyze the collection once, option `5` to explore cluster counts, and option `3` to perform subsequent grouping runs without reanalyzing cached tracks.

For example, grouping into 10 clusters creates a directory structure like this:

```text
Grouped Music/
└── Clusters_K10/
    ├── Cluster_01/
    ├── Cluster_02/
    ├── ...
    └── Cluster_10/
```

Files are copied, not moved. The original audio collection is left intact. Ensure sufficient free space in the output location.

## License

Licensed under the [Apache License 2.0](LICENSE).
