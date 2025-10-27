AI Image Caption Generator

An end-to-end deep learning project that automatically generates descriptive captions for images. This project combines computer vision and natural language processing (NLP) using CNN + LSTM architecture and provides an easy-to-use Streamlit web interface.

Overview

The AI Image Caption Generator is designed to understand the content of an image and describe it in natural language.
It uses a pretrained CNN (Convolutional Neural Network) model for image feature extraction and an LSTM (Long Short-Term Memory) network to generate captions word by word.

To balance performance and memory usage, MobileNetV2 was used for feature extraction instead of heavy models like VGG16, making the application faster and more resource-efficient.

Main Steps:

Extract image features using a pretrained CNN (MobileNetV2 or VGG16)

Process text captions and tokenize words

Train an LSTM-based caption generator

Deploy a Streamlit web app for live caption generation

Dataset

The project is trained on the Flickr8k dataset, which contains 8,000+ real-world images, each with five descriptive captions.
This dataset provides a solid base for learning both image and text relationships.

⚙️ Installation

Clone the repository:

git clone https://github.com/sathishmca410/AI-Image-Caption-Generator.git
cd AI-Image-Caption-Generator


Install dependencies:

pip install -r requirements.txt


Run the application locally:

streamlit run app.py

🧩 Model File Information (mymodel.h5)

The trained model file mymodel.h5 stores the final weights of the deep learning model used to generate captions.
It combines visual and textual learning from the training phase.

🔹 Why It’s Not Uploaded

The file size exceeds GitHub’s 100 MB limit, so it’s not included in the repository to avoid upload errors and slow downloads.

🔹 Contents of mymodel.h5

Pretrained CNN + LSTM model weights

Learned mappings between image features and text tokens

Training results from the Flickr8k dataset

🔹 How to Use or Recreate It

Option 1: Get the Model File

You can request the trained model from the author.

Once received, place it in the main project directory:

AI-Image-Caption-Generator/

├── mymodel.h5

├── app.py

├── tokenizer.pkl

└── ...


Option 2: Train Your Own Model

Open the notebook file image-captioner.ipynb.

Run all cells after downloading the Flickr8k dataset.

After training, save your model as:

model.save('mymodel.h5')

🖥️ Deployment on Streamlit

To make the model accessible online using Streamlit Cloud:

Fork the repository to your GitHub account.

Log in to Streamlit Cloud
.

Create a new app and link your GitHub repo.

Add this configuration in your Streamlit settings:

[server]
headless = true
port = $PORT
enableCORS = false


Click Deploy — your AI Caption Generator will be live.

📁 Project Structure
AI-Image-Caption-Generator/

│

├── app.py                  # Streamlit app script

├── image-captioner.ipynb   # Model training notebook

├── tokenizer.pkl           # Saved tokenizer object

├── requirements.txt        # Python dependencies

└── screenshots/            # output
    
      └── screen 1.png           
    
      └── screen 2.png 
    
      └── screen 3.png             
    
      └── screen 4.png  
    
      └── screen 5.png    

Future Enhancements

Beam Search: Generate multiple caption variations for better accuracy.

Fine-Tuning: Adjust model layers and parameters for better results.

Dataset Expansion: Train with Flickr30k or MS COCO for higher accuracy.

Multilingual Captions: Extend to support captions in multiple languages.

Enhanced UI: Add progress indicators and image previews in the web app.

🐞 Reporting Issues

If you find a bug or have suggestions for improvements, please open an issue on the GitHub repository.

Conclusion

The AI Image Caption Generator demonstrates how vision and language models can work together to interpret and describe images intelligently.
It’s a strong foundation for more advanced AI-based applications such as visual storytelling, accessibility tools, and automated image indexing systems.
