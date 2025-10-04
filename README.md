# 🌊 AI-Powered Environmental Disaster Simulation

This project is a web-based dashboard that leverages AI-driven image generation to visualize and assess environmental damage from floods. The application allows users to interactively select any location on a world map, fetches recent satellite imagery for that area using Google Earth Engine, and generates a realistic "post-flood" simulation.

The core of this project uses a powerful **Stable Diffusion Inpainting** model. This technique is guided by an **automatically generated mask** to apply flood effects only to relevant areas (like fields and plains), preserving urban structures and ensuring a stable, high-quality result without the need for custom model training.

### ✨ Features

- **Interactive Map Interface:** Select any area of interest in the world by drawing a rectangle.
- **On-the-Fly Satellite Data:** Fetches the latest cloud-free satellite imagery from Google Earth Engine for the selected location.
- **AI-Powered Simulation:** Uses a pre-trained, state-of-the-art Stable Diffusion Inpainting model.
- **Automated Masking:** Intelligently identifies non-urban areas based on color to create a simulation mask automatically. No manual editing is required.
- **Severity Control:** A sidebar slider allows users to select the flood intensity (Moderate, Severe, Catastrophic), which controls the AI's creative guidance.
- **Quantitative Damage Assessment:** Calculates a Structural Damage Score (based on SSIM) between the "before" and "after" images.
- **Swipeable Image Comparison:** An interactive slider to easily compare the original and simulated images.

### 💻 Technology Stack

- **Backend & Dashboard:** Python, Streamlit
- **AI Model:** Stable Diffusion Inpainting (`runwayml/stable-diffusion-inpainting`)
- **Core Libraries:** Diffusers, PyTorch, Folium, scikit-image, Streamlit
- **Data Source:** Google Earth Engine (GEE)

---

## 📂 Final Project Structure

The project is organized into a clean, modular structure. For the final application, only the following files are required:

```
Major Project/
├── app.py              # The main Streamlit user interface.
├── scripts/
│   ├── __init__.py     # Makes the 'scripts' folder a Python package.
│   └── pipeline.py     # The core AI and data logic (the "engine").
├── requirements.txt    # A list of all Python dependencies.
└── README.md           # This file.
```

---

## ⚙️ Project Workflow Explained

The application follows a simple, powerful, and automated workflow:

1.  **User Interaction:** The user opens the Streamlit app and uses the map's drawing tool to select a rectangular Area of Interest (AOI). They also select a desired flood severity from the sidebar.
2.  **Data Fetching:** When the "Simulate" button is clicked, `app.py` calls a function in `scripts/pipeline.py`. This function sends the coordinates of the AOI to the **Google Earth Engine (GEE)** API. GEE finds the best recent, cloud-free satellite image for that exact area and sends it back.
3.  **Automated Mask Generation:** The `pipeline.py` script takes the downloaded "before" image and processes it. It uses color analysis (specifically, the HSV color space) to identify pixels corresponding to vegetation and fields, creating a black-and-white **mask**. White areas on the mask are designated for flooding.
4.  **AI Inpainting:** The script then sends three things to the pre-trained **Stable Diffusion Inpainting model**:
    - The original "before" image.
    - The automatically generated mask.
    - A text prompt (e.g., "murky brown floodwater") that is enhanced by the user's selected severity level.
5.  **Image Generation:** The AI model uses the mask as a guide and "paints" the flood texture described in the prompt onto the white areas of the mask, leaving the black areas untouched.
6.  **Analysis & Display:** The final "after" image is sent back to the `app.py` dashboard. A **damage score (SSIM)** is calculated by comparing the "before" and "after" images. The results are then displayed to the user in the interactive swipeable viewer.

---

## 🚀 Setup and Running the Application

This guide will walk you through setting up and running the project locally.

### Phase 1: Account Registrations

Before running the code, you must set up the necessary cloud accounts.

- **Google Earth Engine (GEE) Account:** Sign up at the [GEE website](https://earthengine.google.com/).
- **Google Cloud Project:** Create a project in the [Google Cloud Console](https://console.cloud.google.com/), find your **Project ID**, and **ENABLE** the **"Google Earth Engine API"**.
- **Register Project:** Visit `https://code.earthengine.google.com/register?project=YOUR_PROJECT_ID` (replacing with your ID) to register it.
- **Set Permissions:** In the Cloud Console, go to **"IAM & Admin"**, **"GRANT ACCESS"** to your own email, and assign the role **`Service Usage Consumer`**.

### Phase 2: Local Environment Setup

1.  **Clone the Repository:** `git clone https://github.com/your-username/your-repository.git` and `cd` into it.
2.  **Create Conda Environment:** `conda create --name disaster-sim python=3.9 -y`
3.  **Activate Environment:** `conda activate disaster-sim`
4.  **Install Dependencies:** `pip install -r requirements.txt`
5.  **(Recommended for GPU)**: If you have an NVIDIA GPU, upgrade PyTorch using the official command from the [PyTorch website](https://pytorch.org/get-started/locally/) for your CUDA version.

### Phase 3: Final Configuration and Launch

1.  **Configure Project ID:** Open the file `scripts/pipeline.py` and replace the placeholder in `ee.Initialize(project='...')` with **your actual Google Cloud Project ID**.
2.  **Run the App:** In your terminal (from the project root folder), run:
    `bash
    streamlit run app.py
    `
    The application will launch in your web browser. The first run will be slow as it downloads the ~2GB AI model. Subsequent runs will be much faster.
