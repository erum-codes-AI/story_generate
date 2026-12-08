📖 AI Storyteller Studio

An AI-powered storytelling application built with Python and Streamlit. Generate creative stories, beautiful illustrations, and voice narrations using Hugging Face AI models.

✨ Features

The application provides three AI-powered features:

📝 1. Story Generation
Uses Qwen2.5-0.5B-Instruct.
Generates creative stories based on user input.
Produces cheerful stories in simple English.
🎨 2. AI Image Generation
Uses Stable Diffusion Turbo (SD-Turbo).
Converts story ideas into illustrations.
Supports multiple artistic styles:
Colorful storybook illustration
Soft watercolor painting
Cute 3D cartoon style
Retro pixel art
Allows users to download generated images in PNG format.
🔊 3. Voice Generation
Uses Facebook MMS-TTS English.
Converts stories or user-provided text into speech.
Plays generated narration directly in the application.
Supports WAV audio downloads.
🛠️ Technologies Used
Python
Streamlit
PyTorch
Hugging Face Transformers
Hugging Face Diffusers
Stable Diffusion Turbo
Qwen2.5
MMS-TTS
NumPy
SciPy
📂 Project Structure
text
story_generate/
│
├── app.py
├── requirements.txt
└── README.md

⚙️ Installation
1. Clone the Repository
bash
git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the Project Folder
bash
cd story_generate

3. Create a Virtual Environment (Optional)
bash
python -m venv venv


Activate it:

Windows:

bash
venv\Scripts\activate


Linux / macOS:

bash
source venv/bin/activate

4. Install Dependencies
bash
pip install -r requirements.txt

5. Run the Application
bash
streamlit run app.py


The application will open in your browser.

📦 Requirements

The project uses the following Python libraries:

text
streamlit
torch
transformers
diffusers
accelerate
scipy
numpy
pillow
safetensors
sentencepiece

☁️ Deploy on Streamlit Community Cloud

You can deploy this project online using Streamlit Community Cloud.

Upload your project files to GitHub.
Visit https://share.streamlit.io/
Sign in using your GitHub account.
Click Create app.
Select your GitHub repository.
Select the app.py file.
Click Deploy.

Streamlit Cloud will automatically install dependencies from requirements.txt.

Note: AI models require significant memory and processing power. Image generation with Stable Diffusion Turbo may be slow or exceed available resources on free CPU-based hosting.

🤖 AI Models
Feature	Model
Story Generation	Qwen/Qwen2.5-0.5B-Instruct
Image Generation	stabilityai/sd-turbo
Voice Generation	facebook/mms-tts-eng

Models are downloaded from Hugging Face when first loaded.

🎯 Project Objective

The main objective of AI Storyteller Studio is to combine natural language processing, image generation, and text-to-speech technology into one interactive application.

It provides users with an easy way to transform simple ideas into complete multimedia storytelling experiences.

👨‍💻 Author

Developed as an AI-powered storytelling project using Python, Streamlit, and Hugging Face models.

📄 License

This project is intended for educational and research purposes. Refer to the individual AI model licenses and terms of use before commercial deployment.

⭐ If you like this project, consider giving the repository a star on GitHub!
