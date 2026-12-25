# Smart Face Detector using OpenCV

A real-time computer vision application built with Python and OpenCV to detect human faces, eyes, and smiles using a webcam. The project uses Haar Cascade classifiers to identify facial features and display detection results in real time.

## 🚀 Features

- **Face Detection:** Detects faces in a live webcam feed.
- **Eye Detection:** Identifies eyes within detected face regions.
- **Smile Detection:** Detects smiles using a Haar Cascade classifier.
- **Real-Time Processing:** Processes webcam frames continuously.
- **Visual Feedback:** Draws green rectangles around detected faces and displays detection labels.
- **Simple Controls:** Press `q` to close the application.

## 🛠️ Technologies Used

- Python
- OpenCV
- Haar Cascade Classifiers
- Computer Vision

## 📁 Project Structure

```text
Smart-Face-Detector/
│
├── face_detector.py
├── requirements.txt
└── README.md
```

**Note:** The Haar Cascade XML files are loaded from OpenCV's installed data directory, so separate XML files are not required.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Smart-Face-Detector.git
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Navigate to the Project Folder

```bash
cd Smart-Face-Detector
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python face_detector.py
```

Allow camera access if prompted. The webcam window will display detected faces, eyes, and smiles.

Press **`q`** to exit.

## 📦 Requirements

Add the following dependency to `requirements.txt`:

```text
opencv-python
```

You will also need:

- Python 3.x
- A working webcam
- Camera access permissions

## 🧠 How It Works

1. OpenCV accesses the webcam using `cv2.VideoCapture(0)`.
2. Each video frame is converted into grayscale to simplify image processing.
3. The face Haar Cascade classifier detects faces in the frame.
4. Eye and smile classifiers analyze the detected face regions.
5. Rectangles and text labels are displayed on the webcam feed.
6. The process continues until the user presses `q`.

## 🎯 Learning Outcomes

- Understanding basic computer vision concepts.
- Working with OpenCV image processing functions.
- Implementing Haar Cascade-based object detection.
- Processing live video streams from a webcam.
- Building a practical Python computer vision project.

## 🔮 Future Improvements

- Add facial recognition to identify known individuals.
- Count the number of faces detected.
- Save captured images when a face is detected.
- Improve detection accuracy under different lighting conditions.
- Build a graphical user interface for easier interaction.

## 👨‍💻 Author

**Sunny Kumar**

- GitHub: [sunnykumarpm7-code](https://github.com/sunnykumarpm7-code)
- LinkedIn: [Sunny Kumar](https://www.linkedin.com/in/sunny-kumar-230aaa309)

## 📄 License

This project is intended for educational and learning purposes. You may add an MIT License if you want to allow reuse and modification under its terms.
