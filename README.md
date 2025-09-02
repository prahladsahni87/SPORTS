# 🏅 AI-Powered Sports Talent Assessment – Prototype

This is a **single-file prototype web application** that demonstrates how AI/ML can be used for **democratizing sports talent assessment**.  
It allows athletes to record performance videos, run lightweight on-device analysis, detect possible cheating, and submit results securely to officials.  

---

## 🚀 Features

### 👟 Athlete App
- **Video Capture**: Uses device camera for test recording.  
- **Supported Tests**:  
  - Standing Broad Jump → estimates hang-time & jump height (`h ≈ g·t²/8`)  
  - Sit-ups (30s) → counts reps using motion energy peaks  
  - 20m Sprint → manual stopwatch timing with liveness detection  
- **On-Device Analysis**: Basic heuristic analysis in-browser (replaceable with Pose Estimation models later).  
- **Cheat Detection**: Flags frozen frames, abnormal FPS.  
- **GPS & Integrity**: Captures GPS coordinates and frame-hash for authenticity.  
- **Secure Submit**: Payload encrypted with **AES-GCM** before sending to backend.  
- **Download Results**: Export performance as JSON.  

### 🖥️ Officials Dashboard
- **Submissions Table**: View all athlete submissions (stored locally in `localStorage`).  
- **Playback & Metrics**: Replay submitted videos and inspect details.  
- **Export Data**: Download submissions as CSV for further analysis.  
- **Local-Only Demo**: Works offline, no backend required.  

---SPORTS/
├── index.html # Single-file prototype (HTML + CSS + JS)


---

## 🛠️ Tech Stack
- **Frontend**: HTML5, CSS3, Vanilla JavaScript  
- **Video API**: `navigator.mediaDevices.getUserMedia` + `MediaRecorder`  
- **Crypto**: Web Crypto API (`AES-GCM` encryption)  
- **Storage**: Browser `localStorage`  
- **Deployment**: GitHub Pages / any static server  

---

## ▶️ How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/prahladsahni87/SPORTS.git
   cd SPORTS
2. Open index.html in a browser (Chrome recommended).

3. Allow camera + location permissions.

4. Start recording and test the prototype!

## 📂 Project Structure
