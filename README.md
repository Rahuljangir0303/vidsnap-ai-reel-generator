# vidsnap-ai-reel-generator
AI-powered reel generator built with Flask and FFmpeg that converts images and text into Instagram-ready videos.
# 🎬 VidSnap AI - Reel Generator

VidSnap AI is a Flask-based Python web application that allows users to generate reels/videos by uploading images and adding custom text. The system processes user inputs, organizes them using UUID-based folders, and prepares them for automated video generation using FFmpeg.

This project demonstrates backend automation, file handling, and media processing workflows.

---

## 🚀 Features

* 📤 Upload multiple images
* ✍️ Add custom text/description
* 🧠 Unique folder creation using UUID
* 📁 Automatic file organization
* 📝 Generates `desc.txt` and `input.txt` for processing
* 🎬 FFmpeg-based reel generation pipeline
* 🖼️ Gallery to view generated reels

---

## 🛠️ Tech Stack

* **Backend:** Python (Flask)
* **Processing:** FFmpeg
* **Frontend:** HTML, CSS
* **Utilities:** UUID, Werkzeug

---

## 📂 Project Structure

```id="real123"
VID SNAP AI/
│── main.py
│── generate_process.py
│── text_to_audio.py
│── config.py
│── ffmpeg_command.txt
│── sample_input_ffmpeg.txt
│── done.txt
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── create.html
│   ├── gallery.html
│
├── static/
│
├── user_uploads/
```

---

## ⚙️ How It Works

1. User uploads images through the web interface
2. User enters custom text/description
3. A unique folder is created using UUID
4. Uploaded files are stored inside `user_uploads/UUID/`
5. `desc.txt` file stores the description
6. `input.txt` file is generated for FFmpeg processing
7. FFmpeg commands (from `ffmpeg_command.txt`) are used to generate reels
8. Generated videos are displayed in the gallery

---

## ▶️ Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/your-username/vidsnap-ai-reel-generator.git
```

### 2. Navigate to project folder

```
cd vidsnap-ai-reel-generator
```

### 3. Install dependencies

```
pip install flask
```

### 4. Run the application

```
python main.py
```

---

## 📌 Requirements

* Python 3.x
* FFmpeg installed and added to system PATH

---

## 🎯 Usage

* Open the web app in browser
* Upload images
* Add text
* Generate reel
* View generated output in gallery

---

## 🚧 Future Improvements

* 🤖 AI-based caption generation
* 🎤 Text-to-speech integration
* 📲 Direct social media sharing
* ⏳ Processing progress indicator
* 🎨 Improved UI/UX

---

## 👨‍💻 Author

**Rahul Jangir**

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you like this project, give it a star!
