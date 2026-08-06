# BSS Professional YouTube Downloader

A robust, feature-rich YouTube video downloader built in Python with comprehensive error handling, progress tracking, and multiple download options.

**Author**: Watchman Eugenius  
**Version**: 1.0.0  
**Date**: 2026

---

## Features

- ✅ Download videos in highest or lowest quality
- ✅ Select specific resolution (e.g., 720p, 1080p)
- ✅ Batch download from text file containing URLs
- ✅ Real-time progress bar with percentage
- ✅ Video information preview before download
- ✅ Comprehensive logging (download_log.txt)
- ✅ Download statistics tracking
- ✅ Custom output filename support
- ✅ Interactive CLI mode
- ✅ Professional argument parsing

---

## Installation

### Prerequisites
- Python 3.6 or higher
- pip package manager

## Step 1: Clone the repository
```bash
git clone https://github.com/eugenius-watchman/python_automation2.git
cd python_automation2
```
## step 2: Install dependencies
pip install pytube

## step 3: Run the downloader
python yt_downloader.py

## Usage
# Download a video (highest quality by default)
python yt_downloader.py https://youtube.com/watch?v=VIDEO_ID

# Download with specific quality
python yt_downloader.py https://youtube.com/watch?v=VIDEO_ID -q 720p

# Download with custom filename
python yt_downloader.py https://youtube.com/watch?v=VIDEO_ID -o my_video

# Specify download directory
python yt_downloader.py https://youtube.com/watch?v=VIDEO_ID -d ~/Downloads

# Show video info without downloading
python yt_downloader.py https://youtube.com/watch?v=VIDEO_ID -i

# Batch download from text file
python yt_downloader.py -b urls.txt -q 720p

# Show download statistics
python yt_downloader.py -s

# Interactive mode (prompts for URL)
python yt_downloader.py

Command Line Arguments
Argument	Description
url	              YouTube video URL to download
-d, --directory	  Download directory path ...default: current directory
-q, --quality	    Video quality: highest, lowest, or resolution like 720p (default: highest)
-o, --output	    Output filename ...without extension
-i, --info	      Show video information without downloading
-b, --batch	      Batch download from text file containing URLs
-s, --stats	      Show download statistics

# Batch Download Example
Create a text file urls.txt with one URL per line:
https://youtube.com/watch?v=abc123
https://youtube.com/watch?v=def456
https://youtube.com/watch?v=ghi789

Then run:
python yt_downloader.py -b urls.txt -q 720p

python_automation2/
├── yt_downloader.py       # Main application
├── yt_downloader2.py      # Alternative version
├── downloads/             # Downloaded videos ...created automatically)
├── download_log.txt       # Activity log ...created automatically)
└── README.md              # This file

# Logging
============================================================
BSS YOUTUBE DOWNLOAD LOG
Started: 2026-08-06 14:30:22
Download directory: /home/username/python_automation2
============================================================
[2026-08-06 14:32:15] SUCCESS: My Video Title - Quality: 720p
[2026-08-06 14:35:40] FAILED: Invalid URL - Pytube Error: ...

# Error handling
The downloader handles common errors gracefully:
Invalid URLs
Private/deleted videos
Network connection issues
Insufficient disk space
Missing directories ...auto-created

# Contributing
1. Fork the repository
2. Create a feature branch: git checkout -b feature/your-feature
3. Commit changes: git commit -m "Add your feature"
4. Push: git push origin feature/your-feature
5. Open a Pull Request

# License
This project is open source and available under the MIT License.

# Disclaimer
This tool is for educational and personal use only.
Please respect YouTube's Terms of Service and copyright laws.
Do not download copyrighted content without permission.

# Contact
Author: Watchman Eugenius
GitHub: eugenius-watchman

