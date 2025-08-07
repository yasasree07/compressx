# CompressX – File Compression Tool

## About
CompressX is a web application built with Django that allows users to compress and decompress files through a simple interface. It helps reduce file size for easier storage and sharing.

## Features
- Upload and compress/decompress files
- Supports formats like `.zip` and `.gz`
- User-friendly web interface
- Fast processing using Python libraries

## Tech Stack
- **Backend**: Python, Django
- **Frontend**: HTML, CSS
- **Libraries**: zipfile, gzip, shutil, os

## Setup Instructions

1. Clone the Repository
git clone https://github.com/yasasree07/compressx.git
cd compressx
2. Set Up Virtual Environment (Optional)
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
3. Install Dependencies
pip install -r requirements.txt
4. Run the Server
python manage.py runserver
5. Open in Browser
http://127.0.0.1:8000/

## Folder Structure
compressx/
├── compressor/         # App logic
├── templates/          # HTML files
├── static/             # CSS, JS
├── media/              # Uploaded files
├── manage.py
└── requirements.txt


