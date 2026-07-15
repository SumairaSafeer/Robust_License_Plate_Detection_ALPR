# Robust Automatic License Plate Detection and Extraction  
### Under Real-World Conditions

---
**Course**          : Digital Image Processing  
**Project Type**    : Complex Engineering Problem (CEP)  
**Student**         : Sumaira Safeer  
**Registration No** : FA22-BCE-019  
**Semester**        : VIII (SP2026)  
**Instructor**      : Akbar Ali Khan  
**University**      : COMSATS University Islamabad, Attock Campus  
**Date**            : May 20, 2026  

---

## 1. Project Overview
This project presents a complete classical **Digital Image Processing (DIP)** pipeline for **Automatic License Plate Recognition (ALPR)**.  

The system detects and extracts vehicle license plates under challenging real-world conditions such as:
- Variable lighting (day, night, glare, shadows)
- Perspective distortion and plate tilt
- Motion blur and noise
- Different plate formats (including Pakistani plates)

The solution is built **without deep learning or GPU**, making it lightweight and suitable for resource-constrained environments.

---

## 2. Key Features
- Robust classical DIP pipeline (no deep learning)
- CLAHE for contrast enhancement under uneven lighting
- Morphological Blackhat operation for plate highlighting
- Multiple edge detection algorithms: **Canny**, **Sobel**, and **Edgeless**
- Contour filtering based on aspect ratio and area
- Optional OCR using Tesseract
- Debug mode for visualizing intermediate steps
- Clean single-file implementation

---

## 3. Processing Pipeline
| Step | Process                        | Purpose                              |
|------|--------------------------------|--------------------------------------|
| 1    | Image Acquisition              | Load and resize image                |
| 2    | Noise Reduction                | Bilateral Filter / Gaussian Blur     |
| 3    | Contrast Enhancement           | CLAHE                                |
| 4    | Morphological Operation        | Blackhat (highlights dark plates)    |
| 5    | Edge Detection                 | Canny / Sobel / Edgeless             |
| 6    | Morphological Dilation         | Connect broken edges                 |
| 7    | Contour Detection & Filtering  | Area + Aspect Ratio filtering        |
| 8    | Plate Extraction               | Crop the best candidate              |
| 9    | OCR (Optional)                 | Tesseract character recognition      |

---

## 4. Algorithm Comparison
| Algorithm | Accuracy | Best Use Case              | Speed   | Noise Tolerance |
|-----------|----------|----------------------------|---------|-----------------|
| Canny     | High     | Noisy / Low Contrast       | Medium  | High            |
| Sobel     | Good     | Clear, Well-lit Plates     | Fast    | Medium          |
| Edgeless  | Medium   | High Contrast Images       | Fastest | Low             |

**Selected Algorithm**: Canny (best performance under real-world conditions)

---

## 5. Technologies Used
- **Language**: Python 3.13
- **Libraries**:
  - OpenCV (`opencv-contrib-python`)
  - NumPy
  - imutils
  - scikit-image
  - pytesseract (Tesseract OCR)

---

## 6. Installation
```bash
pip install opencv-contrib-python.
pip install numpy imutils scikit-image.
pip install pytesseract.

## 👩‍🎓 Author

**Sumaira Safeer**  
Computer Engineer 
COMSATS University Islamabad, Attock Campus  
[LinkedIn](https://www.linkedin.com/in/sumaira-safeer-948804418/)

