# Ubuntu Image Fetcher

*A Python program inspired by the Ubuntu philosophy: "I am because we are."*

---

## Overview

The **Ubuntu Image Fetcher** is a mindful tool that connects you to the wider internet community by fetching images from provided URLs and organizing them locally. It emphasizes **community, respect, and sharing** by handling errors gracefully, preventing duplicates, and ensuring safe downloads.

---

## Project Folder Structure

```
Ubuntu_Image_Fetcher/
│── README.md
│── ubuntu_image_fetcher.py
│── requirements.txt
│── Fetched_Images/  # Directory where downloaded images are saved
```

---

## Features

* Fetch images from **one or multiple URLs** at once
* Automatically **creates a `Fetched_Images` directory**
* **Prevents duplicate downloads** by checking content
* **Validates content type** to ensure only images are saved
* **Limits file size** for security and practicality
* Handles **network and file errors gracefully**
* Generates **unique filenames** when needed

---

## Installation

1. **Clone the repository**:

```bash
git clone <your-github-repo-url>
cd Ubuntu_Requests
```

2. **Install dependencies**:

```bash
pip install -r requirements.txt
```

---

## Usage

Run the program using Python:

```bash
python ubuntu_image_fetcher.py
```

**Example Input:**

```
Please enter image URLs separated by commas: 
https://example.com/image1.jpg, https://example.com/image2.png
```

The images will be saved to the `Fetched_Images/` directory.

---

## Ubuntu Principles Implemented

* **Community**: Connects to shared resources on the web
* **Respect**: Handles errors without crashing or overwriting files
* **Sharing**: Organizes fetched images for later appreciation
* **Practicality**: Provides a functional tool to download images safely

---

## Requirements

* Python 3.8+
* `requests` library

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## Notes

* Only common image types (`.jpg`, `.png`, `.gif`, `.webp`) are allowed
* Maximum file size is **10 MB** to prevent oversized downloads
* Duplicate images are skipped to avoid redundancy

---

## License

This project is open for learning and sharing. Please give credit when using it in your projects.

---

*"A person is a person through other persons." — Ubuntu Philosophy*
