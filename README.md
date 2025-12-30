Transformers Sentiment Analysis








📌 Project Overview

This project is a Sentiment Analysis system that classifies any input sentence as POSITIVE 😊 or NEGATIVE 😞 using a state-of-the-art pre-trained Transformer model from Hugging Face — no training required!

Powered by modern Natural Language Processing (NLP) techniques, this project demonstrates how easily powerful AI models can be deployed for real-world tasks.

✨ Features

✔ Uses pre-trained Transformer models
✔ No dataset or training required
✔ High accuracy & fast inference
✔ Simple and beginner-friendly code
✔ Works on any custom text input

🛠 Tech Stack

Python 🐍

Hugging Face Transformers 🤗

PyTorch 🔥

NLP (Natural Language Processing)

📦 Installation

Clone the repository:

git clone https://github.com/your-username/transformers-sentiment-analysis.git
cd transformers-sentiment-analysis


Install dependencies:

pip install transformers torch

🚀 Usage
from transformers import pipeline

sentiment_analyzer = pipeline("sentiment-analysis")

text = "I absolutely love this project!"
result = sentiment_analyzer(text)

print(result)

✅ Output Example
[{'label': 'POSITIVE', 'score': 0.9998}]

🧪 Example Predictions
Input Sentence	Sentiment
I love AI and machine learning	😊 POSITIVE
This is the worst experience ever	😞 NEGATIVE
The product works fine	😊 POSITIVE
📚 Model Used

Model Name: distilbert-base-uncased-finetuned-sst-2-english

Source: Hugging Face Model Hub

Task: Binary Sentiment Classification (Positive / Negative)

🎯 Use Cases

Product review analysis

Social media sentiment tracking

Customer feedback classification

Chatbots & virtual assistants

NLP learning projects

📸 Demo (Optional)

You can integrate this with Streamlit or FastAPI to create a web app.

🤝 Contributing

Contributions are welcome!
Feel free to fork, improve, and submit a pull request.

📜 License

This project is licensed under the MIT License.

⭐ Show Your Support

If you found this project helpful, please ⭐ star the repository — it really helps!

👩‍💻 Author

Ananya Das
🔗 GitHub: https://github.com/ananya

🔗 LeetCode: https://leetcode.com/u/fI5B1pAGkE/

If you want, I can also:

🎨 Add a banner image

🌐 Create a Streamlit web app

📦 Convert this into a FastAPI API

🧪 Add test cases

