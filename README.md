## Prototype Development for Image Captioning Using the BLIP Model and Gradio Framework
### NAME : MANOJ KUMAR N
### REGISTER NUMBER : 212225230168
### AIM:
To design and deploy a prototype application for image captioning by utilizing the BLIP image-captioning model and integrating it with the Gradio UI framework for user interaction and evaluation.

### PROBLEM STATEMENT:
To develop an AI-based image captioning application using Google Gemini API and Gradio that automatically generates descriptive captions for uploaded images.

### DESIGN STEPS:

#### Step 1: Import Libraries
Import the required Python libraries, including Gradio and Google GenAI, for image processing and caption generation.

#### Step 2: Configure API Key
Install the required packages and securely enter the Google Gemini API key to connect with the Gemini AI model.

#### Step 3: Create Captioning Function
Define a Python function to accept an uploaded image, send it to the Gemini model, and generate a descriptive caption.

###
PROGRAM:
```

!pip install -q gradio pillow google-genai

import os
import gradio as gr
from google import genai
from getpass import getpass

# Get Gemini API Key
api_key = getpass("Enter your Gemini API Key: ")

# Configure Gemini
client = genai.Client(api_key=api_key)

# Image Captioning Function
def captioner(image):
    try:
        prompt = "Write a short, descriptive caption for this image."

        response = client.models.generate_content(
            model="gemini-3.5-flash-lite",
            contents=[image, prompt]
        )

        return response.text

    except Exception as e:
        return f"Error: {str(e)}"

# Create Gradio Interface
demo = gr.Interface(
    fn=captioner,
    inputs=gr.Image(label="Upload Image", type="pil"),
    outputs=gr.Textbox(label="Generated Caption"),
    title="Image Captioning with Gemini",
    description="Upload an image and generate a short descriptive caption using Google Gemini AI.",
    flagging_mode="never"
)

# Launch Application
demo.launch(share=True)

```

### OUTPUT:

<img width="876" height="812" alt="image" src="https://github.com/user-attachments/assets/8200456e-9e95-48a5-a878-3747215835f5" />


<img width="1917" height="952" alt="image" src="https://github.com/user-attachments/assets/0e9c66c6-3ed2-4d03-9325-2a4505fcfde1" />


### RESULT:
The application successfully generates a short, descriptive caption for an uploaded image using Google Gemini AI.
