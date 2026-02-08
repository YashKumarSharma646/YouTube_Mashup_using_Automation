# YouTube Mashup Automation Pipeline

An end-to-end automated media processing pipeline built using Python and Streamlit.

This application performs the following operations:

- Searches and downloads YouTube videos based on user input  
- Converts videos to audio files  
- Extracts the first 30 seconds from each audio file  
- Merges all extracted clips into a single mashup file  
- Compresses the final output into a ZIP archive  
- Provides downloadable output and optional email delivery  

---

## Application Workflow

1. User enters a YouTube search term  
2. User selects the number of videos to process  
3. The pipeline downloads the videos  
4. Videos are converted to audio  
5. The first 30 seconds of each audio file are extracted  
6. All clips are merged into a single mashup  
7. The final mashup is compressed into a ZIP file  
8. The user downloads the generated output  

---

## Web Interface

Insert a screenshot of the web interface below.

![Web Interface Screenshot](images/image_UI_interface.png)

---

## Output Example

Insert a screenshot of the generated mashup result or email output below.

![Result Screenshot](images/image_Enail_confirmation.png)

---

## Project Structure

```
youtube_mashup_pipeline/
│
├── app.py
├── requirements.txt
├── README.md
│
├── config/
│   └── settings.py
│
├── pipeline/
│   ├── downloader.py
│   ├── audio_converter.py
│   ├── cutter.py
│   ├── merger.py
│   ├── zipper.py
│   └── mailer.py
│
├── utils/
│   └── helpers.py
│
├── data/
│   ├── videos/
│   ├── audios/
│   ├── clips/
│   ├── output/
│   └── zip/
│
└── images/
```

---

## Architectural Design

The system follows a modular pipeline architecture with clear separation of concerns.

- downloader.py handles YouTube video search and download using yt-dlp  
- audio_converter.py converts video files to audio using MoviePy  
- cutter.py extracts fixed-duration audio segments using Pydub  
- merger.py concatenates audio clips into a single mashup  
- zipper.py compresses the final output file  
- mailer.py handles optional email delivery  
- helpers.py manages directory creation and cleanup  

Each module operates independently and can be tested in isolation. The Streamlit UI layer is separated from the processing logic to ensure maintainability and scalability.

---

## Technologies Used

- Python 3.11  
- Streamlit  
- yt-dlp  
- MoviePy (v1.0.3)  
- Pydub  
- FFmpeg  
- Resend API (optional email delivery)  

---

## Installation and Setup

### Clone the Repository

```bash
git clone https://github.com/YashKumarSharma646/youtube-mashup-pipeline.git
cd youtube-mashup-pipeline
```

### Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Ensure FFmpeg is Installed

Verify FFmpeg is installed and added to system PATH:

```bash
ffmpeg -version
```

### Run the Application

```bash
streamlit run app.py
```

---

## Functional Features

- Dynamic selection of number of videos  
- Automated folder creation and cleanup  
- End-to-end processing pipeline  
- ZIP archive generation  
- Optional email integration  
- Clean and modular project structure  

---

## Deployment Considerations

This application requires system-level dependencies such as FFmpeg and performs media-intensive processing. It is best suited for local execution or container-based deployment environments.

For cloud deployment, containerization using Docker is recommended.

---

## Future Enhancements

- Custom clip duration selection  
- Volume normalization  
- Background task processing  
- Docker containerization  
- Cloud storage integration  
- Parallel processing optimization  

---

## Author

Yash Sharma
