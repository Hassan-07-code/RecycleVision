<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&color=0:020617,35:052e16,70:065f46,100:22c55e&text=RecycleVision&fontSize=72&fontColor=ecfdf5&fontAlignY=38&desc=Smart%20Waste%20Classifier%20and%20Eco%20Chatbot&descSize=22&descAlignY=58&animation=fadeIn" width="100%" alt="RecycleVision neon banner"/>

<a href="https://recycle-vision-by-hassan.streamlit.app/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=2600&pause=900&color=22C55E&center=true&vCenter=true&width=900&lines=AI-Powered+Waste+Classification;MobileNetV2+%7C+10+Waste+Classes;Robotics+Semester+Project;Scan.+Classify.+Recycle+Smarter." alt="Animated RecycleVision tagline"/>
</a>

<br/>

<a href="https://recycle-vision-by-hassan.streamlit.app/"><img src="https://img.shields.io/badge/LIVE%20APP-Launch%20RecycleVision-22c55e?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live app"/></a>
<a href="https://github.com/Hassan-07-code/RecycleVision"><img src="https://img.shields.io/badge/GitHub-RecycleVision-020617?style=for-the-badge&logo=github&logoColor=22c55e" alt="GitHub repository"/></a>
<img src="https://img.shields.io/badge/Model-MobileNetV2-065f46?style=for-the-badge&logo=tensorflow&logoColor=white" alt="MobileNetV2"/>
<img src="https://img.shields.io/badge/Validation%20Accuracy-93.59%25-16a34a?style=for-the-badge&logo=target&logoColor=white" alt="93.59 percent validation accuracy"/>

<br/><br/>

<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Streamlit-App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
<img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Keras"/>
<img src="https://img.shields.io/badge/OpenRouter-LLM-7C3AED?style=flat-square&logo=openai&logoColor=white" alt="OpenRouter LLM"/>
<img src="https://img.shields.io/badge/Deployment-Streamlit%20Cloud-0ea5e9?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit Cloud"/>

### 🤖 Robotics Semester Project

**Instructor:** Mr. Muhammad Muzammil ur Rehman

</div>

---

<div align="center">

## 👥 Group Details

| # | Name | Roll Number |
|:---:|---|---|
| 1 | Muhammad Ghufran | `F23BARIN1M01095` |
| 2 | Muhammad Hassan Imtiaz | `F23BARIN1M01101` |
| 3 | Abdullah Abid | `F23BARIN1M01067` |
| 4 | Khansa Yasin | `F23BARIN1M01056` |
| 5 | Momna Rasheed | `F23BARIN1M01110` |
| 6 | Aliza Ramzan | `F23BARIN1M01090` |

</div>

---

## 🌌 Mission Control

**RecycleVision** is an AI-powered Streamlit application that identifies waste from an image, webcam capture, or batch upload, then guides the user toward eco-friendly disposal. A floating Eco-Assistant chatbot adds recycling tips and sustainability guidance in a mobile-ready, neon-inspired interface.

> **Scan. Classify. Recycle smarter.** ♻️

## ⚡ System Capabilities

| Module | What it does |
|---|---|
| 🧠 **Smart Waste Classification** | Detects the waste type from a single image, webcam capture, or batch upload using MobileNetV2. |
| 💬 **Eco-Assistant Chatbot** | Floating WhatsApp-style assistant powered by OpenRouter's LLM for recycling tips and weather-aware disposal advice. |
| 📷 **Real-Time Webcam Mode** | Captures waste through the camera for immediate classification. |
| 🗂️ **Batch Mode** | Classifies multiple images at once with label and emoji overlays plus tracking. |
| 📊 **Dashboard Tracking** | Shows prediction count, class frequency, and eco-stats on the home screen. |
| ✨ **Custom Neon UI** | Vibrant mysterious-themed styling, animations, read receipts, and a responsive layout. |

## 🔬 Neural Core

<div align="center">

| Specification | Value |
|---|---|
| **Architecture** | MobileNetV2 transfer learning (TensorFlow / Keras) |
| **Classification head** | Global Average Pooling → Dense → 10-class Softmax |
| **Dataset** | **19,762** images |
| **Waste classes** | **10** |
| **Best fine-tuning validation accuracy** | **93.59%** |
| **Final saved epoch-10 weights** | **93.24%** validation accuracy |

</div>

### ♻️ Recognized Waste Classes

<div align="center">

`🔋 Battery` · `🌿 Biological` · `📦 Cardboard` · `👕 Clothes` · `🍾 Glass`

`🥫 Metal` · `📰 Paper` · `🧴 Plastic` · `👟 Shoes` · `🗑️ Trash`

</div>

## 🛰️ System Architecture

<div align="center">

**👤 User** → **🖥️ Streamlit UI** → **🖼️ Image / Webcam / Batch** → **🧠 MobileNetV2 (`waste.py`)** → **🏷️ Prediction**

**🏷️ Prediction** → **♻️ Disposal Guidance (`info.py`)** + **📊 Dashboard Tracking**

**💬 Eco-Assistant (`chat_bot.py`)** ⇄ **🌐 OpenRouter LLM**

</div>

## 🛠️ Technology Stack

<div align="center">

| Layer | Technology |
|---|---|
| 🎨 **Frontend** | Streamlit |
| ⚙️ **Backend** | Python, NumPy, Pillow |
| 🧠 **ML Model** | MobileNetV2 (TensorFlow / Keras) |
| 🤖 **LLM API** | OpenRouter (`mistralai/mistral-nemo:free`) |
| ☁️ **Deployment** | Streamlit Cloud |
| 💅 **Chat Styling** | Custom CSS + JS injection |

</div>

## 🚀 Launch Sequence

```bash
# 1. Clone the repository
git clone https://github.com/Hassan-07-code/RecycleVision.git
cd RecycleVision

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch RecycleVision
streamlit run main.py
```

## 🗂️ Repository Map

```text
RecycleVision/
├── app/
│   ├── chat_bot.py        # LLM logic via OpenRouter
│   ├── batch.py           # Batch image classification
│   ├── info.py            # Waste information and disposal guidance
│   ├── utils.py           # Chat utilities
│   └── waste.py           # Model loading and prediction
├── model/
│   └── label_map.json     # Label mapping for MobileNetV2
├── pages/
│   ├── Home.py            # Dashboard screen
│   └── classification.py  # Waste classification UI
├── images/
│   └── bg5.jpg            # Home background
├── main.py                # Root Streamlit app with chatbot
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

<details>
<summary><strong>🔭 Future Upgrades</strong></summary>

<br/>

- Confidence threshold with an honest “uncertain / not recognized” state
- Smart dustbin integration for automated waste segregation
- Larger, more diverse waste dataset
- Model optimization for faster edge and mobile inference

</details>

---

<div align="center">

<a href="https://recycle-vision-by-hassan.streamlit.app/"><img src="https://img.shields.io/badge/▶%20OPEN%20LIVE%20APP-RecycleVision-22c55e?style=for-the-badge" alt="Open live app"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:22c55e,45:065f46,100:020617&section=footer&animation=fadeIn" width="100%" alt="RecycleVision neon footer"/>

### ♻️ RecycleVision — Robotics Semester Project

</div>
