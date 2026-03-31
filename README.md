# Object Detection with Webcam

A real-time object detection project using OpenCV and webcam feed with a web interface. This project detects faces and eyes in real-time from your webcam using Haar cascade classifiers.

## Features

- Real-time face detection using Haar cascades
- Eye detection within detected faces
- Web-based interface using Flask
- Responsive design with modern UI
- Live video streaming in browser

## Requirements

- Python 3.x
- OpenCV
- Flask

## Installation

1. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage

### Web Interface (Recommended)

Run the Flask web application:
```
python main.py
```

Open your browser and navigate to `http://localhost:5000`

The web interface will display:
- Live video feed from your webcam
- Blue rectangles around detected faces
- Green rectangles around detected eyes

### Command Line Version

If you prefer the original command-line version, you can modify the script to run in desktop mode.

## Project Structure

```
.
├── main.py                 # Flask web application
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
├── templates/             # HTML templates
│   ├── index.html         # Main web interface
│   ├── 404.html          # 404 error page
│   └── 500.html          # 500 error page
└── static/                # Static assets
    └── css/
        └── style.css     # Stylesheet
```

## API Endpoints

- `/` - Main web interface
- `/video_feed` - MJPEG video stream
- `/health` - Health check endpoint

## Troubleshooting

- **Video not loading**: Make sure your browser allows camera access
- **Camera not found**: Check that your webcam is properly connected
- **Port already in use**: Change the port in main.py if 5000 is occupied

## Technologies Used

- **OpenCV**: Computer vision library for object detection
- **Flask**: Web framework for Python
- **HTML/CSS**: Frontend interface
- **Haar Cascades**: Pre-trained classifiers for face and eye detection