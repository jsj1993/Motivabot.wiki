Welcome to the Motivabot wiki!
### app.py (Optimized Flask App for Mobile with Future Enhancements)
from flask import Flask, render_template, request, jsonify
from flask_cors import CORS
from chatbot import get_response

# Initialize Flask app
app = Flask(__name__)
CORS(app)  # Enable CORS for frontend communication

# Route for frontend
@app.route('/')
def index():
    return render_template('index.html')

# API Route for chat interaction
@app.route('/chat', methods=['POST'])
def chat():
    user_message = request.json.get("message", "").strip()
    if not user_message:
        return jsonify({"error": "Message is required"}), 400

    bot_response = get_response(user_message)
    return jsonify({"response": bot_response})

# Run Flask app
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)

### chatbot.py (Enhanced AI with Immediate Immersion Features)
from transformers import pipeline
import torch
import speech_recognition as sr
import pyttsx3
from textblob import TextBlob

# Load chatbot model with optimized parameters
chatbot = pipeline("text-generation", model="microsoft/DialoGPT-small", device=0 if torch.cuda.is_available() else -1)
engine = pyttsx3.init()
recognizer = sr.Recognizer()

def get_response(user_message):
    # Sentiment Analysis for Emotional AI
    sentiment = TextBlob(user_message).sentiment.polarity
    mood = "positive" if sentiment > 0 else "negative" if sentiment < 0 else "neutral"
    
    response = chatbot(user_message, max_length=100, pad_token_id=50256, do_sample=True, temperature=0.7, top_k=50)
    bot_reply = response[0]["generated_text"].strip()
    
    # Voice Interaction - Text-to-Speech
    engine.say(bot_reply)
    engine.runAndWait()
    
    return f"[{mood.capitalize()} Mood] {bot_reply}"

def voice_interaction():
    with sr.Microphone() as source:
        print("Listening...")
        audio = recognizer.listen(source)
        try:
            user_message = recognizer.recognize_google(audio)
            return get_response(user_message)
        except sr.UnknownValueError:
            return "I couldn't understand that. Could you repeat?"
        except sr.RequestError:
            return "Speech recognition service is unavailable."
