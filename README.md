# Face-Recognition-Surveillance-for-Semi-Public-Spaces

## Setup Instructions

### 1. Download Required Models

- **Face Detection 0200**  
  [Download from OpenVINO Model Zoo](https://docs.openvino.ai/2023.3/omz_models_model_face_detection_0200.html)

- **Landmarks Regression Retail 0009**  
  [Download from OpenVINO Model Zoo](https://docs.openvino.ai/2023.3/omz_models_model_landmarks_regression_retail_0009.html#outputs)

- **Face Recognition ResNet100 ArcFace (ONNX)**  
  [Download and convert to OpenVINO IR format](https://docs.openvino.ai/2023.3/omz_models_model_face_recognition_resnet100_arcface_onnx.html#download-a-model-and-convert-it-into-openvino-ir-format)

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```
### 3. Run the python file
```bash
python retina.py
```


## Test Cases

### 1.  Multiple face detection: detects multiple faces in a single frame without trouble but also mistakenly detects non-facial objects in long-distance and blurred scenarios  
<img width="1364" height="831" alt="image" src="https://github.com/user-attachments/assets/0e4008af-24a7-4648-9245-7f0695b58f96" />

### 2. Face detection in darker lighting: The system can detect multiple faces successfully under low-light conditions.
<img width="1359" height="740" alt="image" src="https://github.com/user-attachments/assets/d370c98e-2087-4e3f-a1bd-330ad94e061f" />

### 3. Partially Occluded Face: Face detection is performed successfully even in scenarios involving partially occluded or half-visible faces
<img width="1357" height="781" alt="image" src="https://github.com/user-attachments/assets/0a716177-1996-4636-b9b0-bdc36751b9e6" />



