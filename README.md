# Automated Student Photo Downloader

A Python-based automation tool that checks and downloads student photograph files from a specified web server using predefined filename patterns.

The script automates the process of identifying available student photo images by generating different filename suffixes and sending HTTP requests to the server. It verifies the responses and downloads valid image files into a local directory.

## Features

- **Automated Filename Generation:** Generates numeric suffixes (`01–99`) and alphanumeric suffixes (`a1–z9`) to construct possible image filenames.
- **HTTP Request Automation:** Uses Python's `requests` library to check image availability on the configured server.
- **Image Validation:** Checks HTTP status codes and Content-Type headers to identify valid image responses.
- **Automatic Downloading:** Downloads valid JPG images and saves them locally.
- **Failure Handling:** Tracks consecutive failed requests and automatically stops after reaching the configured failure limit.
- **Request Delay:** Implements a configurable delay between requests.
- **Session Management:** Uses `requests.Session()` for managing HTTP connections efficiently.
- **Download Summary:** Displays the total number of successfully downloaded images.

## Technologies Used

- Python 3
- Requests Library
- OS Module
- Time Module
- String Module

## How It Works

1. Configures the target image URL and output directory.
2. Generates possible filename suffixes using numeric and alphabetic combinations.
3. Constructs image URLs using the generated suffixes.
4. Sends HTTP GET requests to check whether each image exists.
5. Validates the server response using the HTTP status code and Content-Type.
6. Downloads valid images into the `Qis_VLSI` folder.
7. Stops execution after three consecutive failed requests.
8. Displays a summary of downloaded images.

## Installation

Install the required dependency:

```bash
pip install requests
```

## Execution

```bash
python downloader.py
```

## Output Structure

```text
Qis_VLSI/
    23491a6601.jpg
    23491a6602.jpg
    23491a66a1.jpg
    23491a66b1.jpg
    ...
```

## Configuration

The following parameters can be customized:

- `BASE_URL`: Target image URL pattern.
- `OUTPUT_FOLDER`: Local directory for downloaded images.
- `DELAY`: Time interval between HTTP requests.
- `MAX_FAILURES`: Maximum consecutive failed requests before stopping.

## Learning Outcomes

This project demonstrates practical Python automation concepts, including HTTP requests, file handling, string manipulation, session management, response validation, exception handling, and automated downloading.

## Disclaimer

This tool should only be used with explicit authorization from the website owner and for legitimate purposes. Student photographs are personal data. Ensure that you have appropriate permission to access, download, and store them, and comply with applicable privacy and data protection requirements.
