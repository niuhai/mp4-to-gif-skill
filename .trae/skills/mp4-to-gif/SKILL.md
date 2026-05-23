---
name: "mp4-to-gif"
description: "Convert MP4 videos to GIF with multiple quality versions. Invoke when user wants to convert video to GIF, make animated GIF from video, or needs different quality/size GIF versions."
---

# MP4 to GIF Converter

This skill converts MP4 video files to GIF format using ffmpeg, producing multiple quality versions.

## Prerequisites

- ffmpeg must be installed and available in PATH
- Verify with: `ffmpeg -version`

## Workflow

### 1. Gather Video Information

Before conversion, probe the video to understand its properties:

```bash
ffprobe -v quiet -print_format json -show_format -show_streams "<input.mp4>"
```

Key properties to note:
- `width` / `height`: Original resolution
- `r_frame_rate`: Original frame rate
- `duration`: Video length in seconds

### 2. Define Output Versions

Always produce **two versions** with the following presets:

| Version | Width | FPS | Description |
|---------|-------|-----|-------------|
| HQ (High Quality) | 800px | 15fps | Better visual quality, larger file size |
| Compact | 480px | 10fps | Smaller file size, suitable for web sharing |

### 3. Convert Using ffmpeg with Palette Optimization

Use the two-pass palette method for best GIF quality:

**HQ Version (800px, 15fps):**

```bash
ffmpeg -i "<input.mp4>" -filter_complex "[0:v] fps=15,scale=800:-1:flags=lanczos,split [a][b];[a] palettegen=max_colors=256:stats_mode=diff [p];[b][p] paletteuse=dither=bayer:bayer_scale=5:diff_mode=rectangle" -y "<output_hq.gif>"
```

**Compact Version (480px, 10fps):**

```bash
ffmpeg -i "<input.mp4>" -filter_complex "[0:v] fps=10,scale=480:-1:flags=lanczos,split [a][b];[a] palettegen=max_colors=256:stats_mode=diff [p];[b][p] paletteuse=dither=bayer:bayer_scale=3:diff_mode=rectangle" -y "<output_compact.gif>"
```

### 4. Output Naming Convention

For input file `video_name.mp4`:
- HQ: `video_name_hq.gif`
- Compact: `video_name_compact.gif`

Output files go in the same directory as the input.

### 5. Report Results

After conversion, report:
- Output file paths
- File sizes of each GIF version
- Any warnings or issues encountered

## Key Parameters Explained

- `fps=N`: Controls frame rate; lower = smaller file, choppier motion
- `scale=W:-1`: Scales width to W pixels, height auto-calculated to preserve aspect ratio
- `flags=lanczos`: High-quality downscaling algorithm
- `palettegen`: Generates optimal 256-color palette from the video
- `stats_mode=diff`: Optimizes palette for frame differences (better for screen recordings)
- `paletteuse=dither=bayer`: Applies Bayer dithering to reduce color banding
- `bayer_scale=5`: Higher dithering scale for HQ, lower for compact
- `diff_mode=rectangle`: Only changes rectangular regions between frames (smaller file)

## Tips

- For screen recordings (OBS, etc.), `stats_mode=diff` works best since most frames share large static areas
- If GIF file size is still too large, reduce width or fps further
- For very long videos (>60s), consider trimming before conversion
