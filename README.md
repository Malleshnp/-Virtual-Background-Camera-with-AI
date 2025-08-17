# 🖼️ Virtual Background Camera with AI

A real-time **virtual background application** built with **OpenCV, Mediapipe, YOLO, and Tkinter/PyQt**.  
This project allows you to replace your webcam background with **solid colors, blur effects, custom images, or looping videos** — all while supporting **gesture controls, smart blur, and real-time object detection**.  

🚀 Designed for **performance and extensibility**, this project demonstrates skills in **computer vision, machine learning, GUI development, and real-time video processing**.  

---

## ✨ Features

- 🎨 **Background Options**  
  - Solid colors (Blue, Green, Red, White)  
  - Gaussian blur  
  - **Smart Blur** (adaptive blur based on user’s distance from the camera using Mediapipe pose estimation)  
  - Custom background image  
  - Custom background video  

- ✋ **Gesture Controls** (Mediapipe Hands)  
  - ✌ V-sign → Capture a photo  
  - ✊ Fist → Start/stop recording  
  - 👍 Thumbs up → Toggle blur  

- 🎥 **Recording & Capture**  
  - Save screenshots as `.png`  
  - Record live video sessions as `.avi`  

- 🐕 **AI-Powered Smart Background**  
  - Uses **YOLOv8 object detection** to detect **people and pets (dogs, cats)**  
  - Combines with Mediapipe segmentation for **fine-grained masking**  
  - Virtual background applied **only to selected objects**  

- ⚡ **Performance Optimizations**  
  - Multithreaded pipeline (separate capture, processing, and display threads)  
  - Optionally uses **TensorFlow Lite** for faster segmentation inference  
  - Downscaled processing for higher FPS  

- 🖥️ **User-Friendly GUI**  
  - Built with **Tkinter** (or PyQt for more advanced UI)  
  - Buttons for quick controls  
  - Sliders for background intensity and blur strength  
  - File dialogs to upload custom image/video backgrounds  

---

## 📂 Project Structure

