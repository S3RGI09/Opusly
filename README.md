# Opusly

[![CI](https://github.com/S3RGI09/Opusly/actions/workflows/ci.yml/badge.svg)](https://github.com/S3RGI09/Opusly/actions/workflows/ci.yml)

**A simple Bash utility for batch audio conversion to the Opus format using FFmpeg.**

Opusly converts supported audio files to `.opus` at a target bitrate of **128 kbit/s**. It can process a directory recursively or a comma-separated list of input files.

![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)
![Codec](https://img.shields.io/badge/Codec-Opus-blue)

## Features

- Converts MP3, AAC and FLAC files.
- Recursively searches an input directory for supported files.
- Accepts a comma-separated list of individual file paths.
- Creates the output directory when it does not exist.
- Uses FFmpeg's `libopus` encoder at `128k`.

## Requirements

- Bash
- [FFmpeg](https://ffmpeg.org/) with the `libopus` encoder available

### Install FFmpeg

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install ffmpeg
```

macOS with Homebrew:

```bash
brew install ffmpeg
```

Windows users can install FFmpeg from the [official download page](https://ffmpeg.org/download.html) and run the script in a Bash-compatible environment.

## Installation

```bash
git clone https://github.com/S3RGI09/Opusly.git
cd Opusly
chmod +x opusly.sh
```

## Usage

```bash
./opusly.sh <input_directory|file1,file2,...> <output_directory>
```

### Convert a directory

The directory is searched recursively for MP3, AAC and FLAC files:

```bash
./opusly.sh ./Music ./Converted
```

### Convert selected files

Pass file paths as a comma-separated first argument:

```bash
./opusly.sh "track-one.mp3,track-two.flac,voice-note.aac" ./Converted
```

The converted files are written to the output directory with the same base name and a `.opus` extension.

## Encoding details

The script invokes FFmpeg with:

```bash
-c:a libopus -b:a 128k
```

The output bitrate is fixed in the current script. Opus is a lossy codec, so converting from another lossy format such as MP3 does not restore lost audio quality. Keep your original files if you may need them later.

## Limitations

- Supported extensions are currently MP3, AAC and FLAC.
- The script does not expose bitrate or codec options through command-line flags.
- Conversion errors are reported by FFmpeg; the script does not provide a separate conversion report.
- Files with identical base names may produce the same output filename.

## License

See the repository's [LICENSE](LICENSE) file.


## Project resources

- [Changelog](CHANGELOG.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
