# Real-Time Object Detection with Webcam

![Object Detection Demo](https://img.shields.io/badge/OpenCV-Real--Time-blue) ![Flask Web App](https://img.shields.io/badge/Flask-Web--Interface-green) ![Python 3.6+](https://img.shields.io/badge/Python-3.6+-yellow)

A comprehensive real-time object detection project that uses your webcam to detect faces and eyes through a modern web interface. Built with OpenCV's powerful computer vision capabilities and Flask for an accessible web experience.

## 🎯 What This Project Does

This application captures live video from your webcam and performs real-time object detection using Haar cascade classifiers. It specifically detects:

- **Faces**: Draws blue rectangles around detected human faces
- **Eyes**: Draws green rectangles around eyes within detected faces

The detection happens in real-time, processing each video frame as it's captured, and displays the results through a clean web interface that you can access from any modern browser.

## ✨ Features

- **Real-time Detection**: Instant face and eye detection from webcam feed
- **Web-Based Interface**: No need to install desktop applications - runs in your browser
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Live Video Streaming**: MJPEG streaming for smooth video playback
- **Error Handling**: Custom error pages for better user experience
- **Health Monitoring**: Built-in health check endpoint
- **Cross-Platform**: Works on Windows, macOS, and Linux

## 🛠️ Prerequisites

Before running this project, ensure you have:

- **Python 3.6 or higher** (Python 3.8+ recommended)
- **Webcam**: Built-in or external camera connected to your computer
- **Operating System**: Windows 10+, macOS 10.12+, or Linux (Ubuntu 18.04+)
- **Browser**: Modern web browser with camera permissions support (Chrome, Firefox, Safari, Edge)

## 📦 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/Rivi19x/Object-detection-computer-vision-.git
cd Object-detection-computer-vision-
```

### Step 2: Create a Virtual Environment (Recommended)

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This will install:
- **OpenCV** (`opencv-python`): Computer vision library
- **Flask**: Web framework for Python
- **NumPy**: Scientific computing (dependency of OpenCV)

## 🚀 Usage

### Running the Application

1. **Activate your virtual environment** (if created):
   ```bash
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Start the web server**:
   ```bash
   python main.py
   ```

3. **Open your browser** and navigate to:
   ```
   http://localhost:5000
   ```

4. **Grant camera permissions** when prompted by your browser

5. **View the detection**: You'll see your webcam feed with blue rectangles around faces and green rectangles around eyes

### Stopping the Application

- Press `Ctrl+C` in the terminal to stop the server
- Or close the terminal window

## 🔍 How It Works

### Technical Overview

1. **Video Capture**: OpenCV's `VideoCapture` captures frames from your webcam
2. **Face Detection**: Haar cascade classifier scans for face patterns in grayscale frames
3. **Eye Detection**: Within detected face regions, another cascade looks for eye patterns
4. **Visualization**: Rectangles are drawn around detected objects
5. **Streaming**: Frames are encoded as JPEG and streamed via MJPEG to the web interface

### Detection Algorithm

The project uses pre-trained Haar cascade classifiers:
- `haarcascade_frontalface_default.xml` for face detection
- `haarcascade_eye.xml` for eye detection

These classifiers work by:
- Converting frames to grayscale
- Applying sliding window technique
- Using AdaBoost algorithm to classify regions
- Drawing bounding boxes around positive detections

## ⚙️ Configuration

### Changing Detection Parameters

You can modify detection sensitivity in `main.py`:

```python
# Adjust scaleFactor (1.1-1.5), minNeighbors (3-6)
faces = face_cascade.detectMultiScale(gray, scaleFactor=1.1, minNeighbors=5)
eyes = eye_cascade.detectMultiScale(roi_gray, scaleFactor=1.1, minNeighbors=5)
```

### Changing Port

To run on a different port, modify the last line in `main.py`:

```python
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

## 🐛 Troubleshooting

### Common Issues and Solutions

**"Camera not accessible" or "Video not loading"**
- Ensure your webcam is connected and not used by other applications
- Grant camera permissions in your browser
- Try refreshing the page and allowing camera access again

**"ModuleNotFoundError"**
- Make sure you've activated your virtual environment
- Reinstall dependencies: `pip install -r requirements.txt`

**"Port already in use"**
- Change the port in `main.py` or kill the process using the port:
  ```bash
  # Find process using port 5000
  lsof -i :5000
  # Kill the process
  kill -9 <PID>
  ```

**"OpenCV Error" on headless systems**
- This app requires a GUI environment. It won't work in Docker containers without X11 forwarding
- For development, run on your local machine

**Poor detection quality**
- Adjust lighting - better lighting improves detection
- Position yourself 2-3 feet from the camera
- Look directly at the camera for best results

### Performance Tips

- Close other applications using the camera
- Use good lighting conditions
- Position camera at eye level
- For better performance, reduce video resolution in the code

## 📁 Project Structure

```
Object-detection-computer-vision-/
├── main.py                 # Main Flask application with video streaming
├── requirements.txt        # Python dependencies
├── README.md              # This documentation
├── templates/             # HTML templates for web interface
│   ├── index.html         # Main page with video display
│   ├── 404.html          # Custom 404 error page
│   └── 500.html          # Custom 500 error page
└── static/                # Static assets
    └── css/
        └── style.css     # Modern responsive styling
```

## 🌐 API Endpoints

- `GET /` - Main web interface
- `GET /video_feed` - MJPEG video stream endpoint
- `GET /health` - Health check (returns JSON status)

## 🛡️ Security Notes

- This application runs a local web server
- Camera access requires user permission
- No data is sent to external servers
- All processing happens locally on your machine

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and test thoroughly
4. Commit your changes: `git commit -am 'Add new feature'`
5. Push to the branch: `git push origin feature-name`
6. Submit a pull request

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt  # If available

# Run with debug mode
FLASK_ENV=development python main.py
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Rivi19x**
- GitHub: [@Rivi19x](https://github.com/Rivi19x)

## 🙏 Acknowledgments

- OpenCV community for the excellent computer vision library
- Flask framework for the web application foundation
- Haar cascade classifiers from OpenCV's pre-trained models

## 📞 Support

If you encounter issues:

1. Check the troubleshooting section above
2. Search existing [GitHub Issues](https://github.com/Rivi19x/Object-detection-computer-vision-/issues)
3. Create a new issue with:
   - Your operating system
   - Python version
   - Error messages
   - Steps to reproduce

---

**Happy detecting!** 🎥🔍