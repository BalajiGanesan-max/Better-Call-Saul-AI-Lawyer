# Better Call Saul AI Lawyer 

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)

An AI-based interactive Chatbot/Virtual Assistant for the Department of Justice's Website - Making Legal Guidance Accessible ⚖️

## 📖 Overview

This prototype showcases an AI-powered legal assistant, "Better Call Saul AI Lawyer," that allows users to interact via both voice and text commands. It utilizes speech recognition, text-to-speech technology, and the Gemini API to provide legal guidance based on Indian laws. Users can ask legal questions through voice or chat modes and receive relevant responses either in text or spoken form.

## ✨ Features

- **🎤 Voice Interaction**: Users can speak their legal queries directly to the chatbot
- **🎧 Speech Recognition**: Utilizes the Web Speech API to convert user speech to text
- **🤖 AI-Powered Responses**: Integrates with the Gemini API to generate informed legal responses
- **🔊 Text-to-Speech**: Converts the AI-generated responses back into speech for seamless interaction
- **🎨 Intuitive UI**: Simple interface with start, pause, and cancel controls
- **💬 Dual Mode**: Switch between text chat and voice interaction modes
- **⚡ Quick Replies**: Pre-configured common legal questions for faster access
- **📝 Markdown Support**: AI responses are formatted for better readability
- **📋 Copy to Clipboard**: Easily copy AI responses
- **👍 Feedback System**: Like/Dislike buttons to improve AI responses
- **🚩 Report Feature**: Flag inappropriate or incorrect responses
- **📱 Responsive Design**: Works seamlessly on desktop and mobile devices

## 🎬 Demo

[![Better Call Saul AI Demo](https://img.youtube.com/vi/J2gA6G6U2ro/0.jpg)](https://youtu.be/J2gA6G6U2ro)

Click the image above to watch the demo video!

## 💻 Technologies Used

- **HTML5** - Structure and layout
- **CSS3** - Styling and responsive design
- **JavaScript** - Core functionality and logic
- **Web Speech API** - Speech recognition and synthesis
- **Gemini API** (Google AI) - Natural language processing and response generation
- **Marked.js** - Markdown parsing
- **Font Awesome** - Icons
- **Lottie** - Animated graphics

## 📊 Workflow

![Workflow Diagram](Images/workflow.png)

The system follows a comprehensive workflow:
1. User opens the website
2. Chooses between Voice Mode or Text Mode
3. Inputs query through speech or text
4. AI processes the query using Gemini API
5. Response is generated and displayed/spoken
6. User can continue, report, or end the interaction

## 🚀 Setup and Installation

### Prerequisites
- Modern web browser with Web Speech API support (Chrome, Edge, Safari)
- Gemini API key from Google AI Studio

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Better-Call-Saul-AI-Lawyer.git
   ```

2. **Navigate to the project directory:**
   ```bash
   cd Better-Call-Saul-AI-Lawyer
   ```

3. **Get your Gemini API key:**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in with your Google account
   - Create a new API key
   - Copy the API key

4. **Update the API key:**
   - Open `script.js`
   - Find line 75 and line 396
   - Replace `"YOUR_GEMINI_API_KEY_HERE"` with your actual API key:
   ```javascript
   const API_KEY = "your_actual_api_key_here";
   ```

5. **Open the application:**
   - Simply open `index.html` in your web browser
   - Or use a local server (recommended):
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx http-server
   ```

## 📖 Usage

### Chat Mode
1. Click the floating chat button (💬) on the bottom right
2. Select **"Chat Mode"** tab
3. Type your legal query in the input box or use quick reply buttons
4. Press Enter or click the send button
5. Receive AI-generated legal guidance in text format
6. Use the copy button to copy responses
7. Like or dislike responses to provide feedback

### Voice Mode
1. Click the floating chat button
2. Select **"Voice Mode"** tab
3. Click the microphone icon 🎤 to start recording
4. Speak your legal query clearly
5. The system will transcribe your speech
6. Listen to the AI-generated spoken response
7. Use ⏯️ play/pause to control audio playback
8. Click ❌ cancel to start a new conversation

## 🎯 Example Queries

- "What is FIR?"
- "What is the legal age of consent in India?"
- "What are the basic rights of a tenant in India?"
- "What are the specific regulations regarding land conversion?"
- "How to file a case in consumer court?"
- "What is the procedure for filing RTI?"

## 📁 Project Structure

```
Better-Call-Saul-AI-Lawyer/
│
├── Images/
│   ├── logo.svg                      # Department of Justice logo
│   ├── team.png                      # Team logo
│   ├── SIH.png                       # Smart India Hackathon logo
│   ├── fab.png                       # Floating action button icon
│   ├── BetterCallSaulAI_Logo.jpg    # Chat header logo
│   └── workflow.png                  # Workflow diagram
│
├── index.html                        # Main HTML file
├── style.css                         # Stylesheet
├── script.js                         # JavaScript functionality
├── .gitignore                        # Git ignore file
├── README.md                         # Project documentation
└── LICENSE                           # MIT License
```

## 🔒 Security Notes

- **Never commit your API key** to version control
- The `.gitignore` file is configured to exclude sensitive files
- Consider using environment variables for production deployment
- Always use HTTPS in production environments

## 🌐 Deployment

### GitHub Pages
1. Push your code to GitHub
2. Go to repository Settings
3. Navigate to Pages section
4. Select `main` branch as source
5. Save and wait for deployment
6. Access at: `https://YOUR_USERNAME.github.io/Better-Call-Saul-AI-Lawyer/`

### Alternative Hosting Options
- **Vercel**: Easy deployment with automatic HTTPS
- **Netlify**: Continuous deployment from GitHub
- **Firebase Hosting**: Google's hosting solution

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This is a prototype AI assistant designed for **educational and demonstration purposes**. It provides general legal information based on Indian laws but should **not be considered as professional legal advice**. Always consult with a qualified lawyer for specific legal matters.

## 🙏 Acknowledgments

- **Google Gemini API** for powering the AI responses
- **[Lottie](https://lottiefiles.com/)** for animated graphics
- **Font Awesome** for icons
- **Marked.js** for markdown rendering
- Inspired by the **Better Call Saul** series
- **Department of Justice, India** for the legal framework

## 📧 Contact

For questions, suggestions, or issues, please open an issue on GitHub or contact the project maintainer.

---

<div align="center">

**Better Call Saul AI Lawyer** - *Making Legal Guidance Accessible to Everyone* ⚖️

Made with ❤️ for legal accessibility

</div>