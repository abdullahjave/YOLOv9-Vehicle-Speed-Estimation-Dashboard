# YOLOv9 Vehicle Speed Estimation Dashboard

A real-time vehicle detection, counting, and speed estimation system using YOLOv9 and Streamlit. This project provides an interactive web dashboard for analyzing traffic videos with vehicle tracking and speed measurement capabilities.

## 🚀 Features

- **Real-time Vehicle Detection**: Uses YOLOv9 for accurate vehicle detection
- **Vehicle Counting**: Counts vehicles entering and exiting defined zones
- **Speed Estimation**: Calculates vehicle speeds using perspective transformation
- **Interactive Dashboard**: Streamlit-based web interface with live metrics
- **Multi-vehicle Support**: Detects cars, trucks, buses, motorcycles, and bicycles
- **Visual Analytics**: Real-time statistics and vehicle tracking visualization

## 📋 Requirements

### System Requirements
- Python 3.8+
- CPU (GPU optional for better performance)
- 4GB+ RAM recommended

### Dependencies
```
torch>=1.7.0
torchvision>=0.8.1
opencv-python>=4.1.1
streamlit
plotly
deep-sort-realtime
absl-py
numpy>=1.18.5
matplotlib>=3.2.2
Pillow>=7.1.2
PyYAML>=5.3.1
requests>=2.23.0
scipy>=1.4.1
tqdm>=4.64.0
```

## 🛠️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/abdullahjave/YOLOv9-Vehicle-Speed-Estimation-Dashboard.git
cd YOLOv9-Vehicle-Speed-Estimation-Dashboard
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
pip install -r dashboard_requirements.txt
```

3. **Download YOLOv9 weights**
```bash
# The yolov9-c-converted.pt should be in the root directory
# If not available, download from:
# https://github.com/WongKinYiu/yolov9/releases/download/v0.1/yolov9-c-converted.pt
```

## 🎯 Usage

### Running the Dashboard

```bash
streamlit run speed_estimation_dashboard.py
```

The dashboard will open in your web browser at `http://localhost:8501`

### Input Video

Place your video file in the project directory and update the video path in `speed_estimation_dashboard.py`:
```python
video_input = "your_video.mp4"
```

### Configuration

You can modify these parameters in the script:

- **Detection confidence**: `confidence < 0.5` (line ~240)
- **Speed regions**: Adjust `speed_region_1` and `speed_region_2` coordinates
- **Counting lines**: Modify `entry_line` and `exit_line` positions
- **Model selection**: Change `yolov9_weights` to use different model variants

## 📊 Dashboard Features

### Metrics Display
- **FPS**: Real-time processing speed
- **Vehicle Enter**: Count of vehicles entering the zone
- **Vehicle Exit**: Count of vehicles exiting the zone  
- **Average Speed**: Real-time speed calculation in km/h

### Visual Elements
- **Live Video**: Processed video with bounding boxes and tracking
- **Speed Regions**: Highlighted areas for speed measurement
- **Counting Lines**: Entry and exit detection lines
- **Statistics Chart**: Vehicle type distribution (when working)
- **Vehicle Statistics**: Breakdown by vehicle type with percentages

## 🔧 Model Variants

| Model | Size | Speed | Accuracy |
|-------|------|-------|----------|
| YOLOv9-T | 2.0M | Fastest | Good |
| YOLOv9-S | 7.1M | Fast | Better |
| YOLOv9-M | 20.0M | Medium | Very Good |
| YOLOv9-C | 25.3M | Slow | Excellent |
| YOLOv9-E | 57.3M | Slowest | Best |

## ⚡ Performance Optimization

### For CPU Usage:
1. Use YOLOv9-S or YOLOv9-T for faster processing
2. Process every 2nd frame: `if frame_count % 2 == 0:`
3. Reduce video resolution
4. Lower detection confidence threshold

### For GPU Usage:
```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
```

## 🎥 Supported Video Formats

- MP4, AVI, MOV, MKV
- Webcam input (set `video_input = "0"`)
- RTSP streams

## 📁 Project Structure

```
yolov9-speed-estimation/
├── speed_estimation_dashboard.py    # Main dashboard application
├── models/                          # YOLOv9 model files
├── utils/                          # Utility functions
├── data/                           # Sample data and configs
├── requirements.txt                # Base dependencies
├── dashboard_requirements.txt      # Dashboard-specific deps
├── yolov9-c-converted.pt          # Pre-trained model weights
├── coco.names                     # Class names file
└── README.md                      # This file
```

## 🚗 Vehicle Classes Detected

- Bicycle (Class ID: 1)
- Car (Class ID: 2) 
- Motorcycle (Class ID: 3)
- Bus (Class ID: 5)
- Truck (Class ID: 7)

## 🔬 Speed Estimation Method

The system uses perspective transformation to convert pixel coordinates to real-world measurements:

1. **Region Definition**: Define speed measurement zones in the video
2. **Perspective Transform**: Map pixel coordinates to real-world coordinates
3. **Distance Calculation**: Track vehicle movement over time
4. **Speed Calculation**: Distance/Time converted to km/h

## 🐛 Troubleshooting

### Common Issues:

1. **Slow Performance**
   - Switch to smaller model (YOLOv9-S)
   - Use GPU if available
   - Process fewer frames

2. **Model Loading Error**
   - Ensure `weights_only=False` in torch.load
   - Check model file path

3. **Streamlit Errors**
   - Use unique keys for dynamic elements
   - Update Streamlit to latest version

## 📝 License

This project is based on YOLOv9 by WongKinYiu. Please refer to the original YOLOv9 license terms.

## 🙏 Acknowledgments

- [YOLOv9](https://github.com/WongKinYiu/yolov9) by WongKinYiu
- [DeepSORT](https://github.com/levan92/deep_sort_realtime) for object tracking
- [Streamlit](https://streamlit.io/) for the web interface

## 📧 Contact

For questions or issues, please open an issue on GitHub or contact [abdullahjave@gmail.com]

---

⭐ **Star this repository if you found it helpful!**