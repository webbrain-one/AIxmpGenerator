# AI XMP Generator 📸

**AI XMP Generator** is an AI-powered $\color{green}{\text{RAW}}$ photography $\color{red}{\text{post-processing}}$ assistant. By deeply analyzing the content and metadata of RAW images combined with user-provided style instructions (e.g., "cinematic," "vintage film," "bright and fresh"), it automatically generates `.xmp` color grading preset files compatible with Adobe Camera Raw (ACR) and Lightroom.

> **Say goodbye to tedious parameter adjustments and let AI become your $\color{red}{\text{post-processing}}$ assistant.**

---

## 🖼️ Interface Preview

![Main Interface Screenshot](image/image1.png)

![Settings Interface Screenshot](image/image2.png)

### Processed Photo Showcase
![Processing Example](image/image3.jpg)
![Processing Example](image/image4.jpg)
![Processing Example](image/image5.jpg)

---

## ✨ Features

-   **Intelligent Image Analysis**: Utilizes multi-modal LLMs like Gemini-3-flash to analyze image exposure, color tendency, and composition.
-   **Full Parameter Coverage**: Automatically generates a complete set of ACR parameters including basic tones, HSL, color grading, point curves (R/G/B), camera calibration, dehaze, and more.
-   **Batch Processing**: Supports multi-threaded concurrent processing for importing entire folders at once.
-   **Multi-Model Support**: Compatible with all models following the OpenAI API format (e.g., GPT-4o, Claude 3.5, or compatible domestic interfaces).
-   **EXIF Information Inheritance**: Automatically reads shooting parameters from RAW files (ISO, shutter speed, aperture, lens info) to assist the AI's judgment.
-   **Fully Customizable**: Supports user-input style descriptions to precisely guide the AI's color grading direction.

---

## 🛠️ Installation Requirements

### Environment Requirements
-   Python 3.8 or higher
-   OS: Windows / macOS / Linux

### Install Dependencies

Run the following command in your terminal or command prompt to install the necessary Python libraries:

```bash
pip install PyQt6 rawpy Pillow requests exifread qtawesome
```

---

## 🚀 Quick Start

1.  **Run the Program**:
    ```bash
    python main.py
    ```

2.  **Configure API**:
    -   Click the **"Settings & System Parameters"** button on the left side of the interface.
    -   Add your AI model configuration:
        -   **Base URL**: e.g., `https://api.openai.com/v1`
        -   **API Key**: Enter your secret key.
        -   **Model Identifier**: e.g., `gpt-4o`.
    -   Click "Save and Apply."

3.  **Import Images**:
    -   Click **"Import Image/Folder"** and select your RAW files (supports `.NEF`, `.DNG`, `.CR3`, `.ARW`, `.CR2`, `.RAF`, etc.).

4.  **Input Requirements**:
    -   Enter your desired style in the **"Color Grading Style Description"** box. For example: *"Cold Japanese cinematic feel, low saturation, slight blue in the highlights."*

5.  **Generate**:
    -   Click **"Start Batch Processing."** Once completed, the `.xmp` files will be automatically generated in the same directory as the RAW images.

6.  **Apply to Photos**:
    -   Open Adobe Camera Raw in Photoshop or Lightroom; these settings will be automatically linked or can be applied via "Import Settings."

---

## ⚙️ System Architecture

The tool's workflow is as follows:
1.  **Parsing**: Uses `rawpy` to extract RAW preview images and `exifread` to extract shooting metadata.
2.  **Step 1 AI Diagnosis**: Sends the thumbnail and metadata to the AI to obtain professional post-processing diagnosis and style suggestions.
3.  **Step 2 Parameter Conversion**: Converts the AI's natural language suggestions into standard XMP JSON formatted data.
4.  **Generation**: Injects the JSON data into a built-in XMP template and writes it to the disk.

---

## ⚠️ Important Notes

-   **API Consumption**: Processing one image calls the API twice (once for image analysis and once for JSON generation). Please monitor your token usage (actual usage with Gemini-3-flash-preview is approximately 0.08 CNY per image).
-   **Image Privacy**: This tool uploads a compressed and scaled temporary JPG preview (default quality 80, long edge 1024px) to the AI server for visual analysis.
-   **RAW Compatibility**: Supports RAW formats from most mainstream camera manufacturers. If you encounter a file that cannot be read, please try converting it to `.DNG`.


## 🤝 Contribution & Feedback

Contributions to improve this project via Issues or Pull Requests are welcome!
-   If the AI-generated parameters are not ideal, you can try modifying `step1_prompt` in `main.py`.
-   If you find EXIF data for certain camera formats cannot be read, please submit a sample file.

---

**If this project helps you, feel free to give it a ⭐ Star!**
