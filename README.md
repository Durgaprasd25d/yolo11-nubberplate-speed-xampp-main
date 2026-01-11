# YOLOv11 Number Plate Detection and Speed Estimation (Windows Support)

This project uses YOLOv11 for real-time number plate detection and PaddleOCR for text recognition. Detected data is saved to a MySQL database via XAMPP.

## Prerequisites

- [Python 3.10+](https://www.python.org/downloads/)
- [XAMPP for Windows](https://www.apachefriends.org/download.html)
- Web Camera or Video File (e.g., `tc.mp4`)

## Step-by-Step Setup (Windows)

### 1. Clone the Repository

Open Command Prompt or PowerShell and run:
```bash
git clone https://github.com/freedomwebtech/yolo11-nubberplate-speed-xampp.git
cd yolo11-nubberplate-speed-xampp
```

### 2. Create and Activate Virtual Environment

```powershell
# Create the virtual environment
python -m venv venv

# Activate the virtual environment
.\venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install ultralytics opencv-python mysql-connector-python paddleocr paddlepaddle
```

### 4. Database Setup (XAMPP)

1. Open the **XAMPP Control Panel**.
2. Click **Start** next to **MySQL**.
3. (Optional) Click **Admin** to open phpMyAdmin and verify the database `numberplates_speed` is created after the first run.

**Note**: The script connects to `localhost` with user `root` and no password by default.

### 5. Run the Project

```bash
python main.py
```

---

## Step-by-Step Setup (Linux)

### 1. Clone and Navigate
```bash
git clone https://github.com/freedomwebtech/yolo11-nubberplate-speed-xampp.git
cd yolo11-nubberplate-speed-xampp
```

### 2. Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install ultralytics opencv-python mysql-connector-python paddleocr paddlepaddle
```

### 4. Start MySQL (XAMPP)
```bash
sudo /opt/lampp/lampp startmysql
```

### 5. Run
```bash
python3 main.py
```

---

## Important Fixes Applied

These fixes ensure the project runs smoothly:

- **PaddleOCR Fix**: Removed deprecated `rec=True` from `main.py` to support newer versions.
- **Speed Fix**: Changed `cv2.waitKey(0)` to `cv2.waitKey(1)` so the video plays automatically.

## Troubleshooting

- **Access Denied**: On Windows, ensure no other MySQL instance (like a standalone MySQL installation) is running on port 3306.
- **Weights**: Ensure `best.pt` is in the same folder as `main.py`.
