# 🤖 Gemini AI Chatbot

A stunning, modern chatbot interface powered by Google's Gemini AI. Features a beautiful dark-themed UI with smooth animations, glassmorphism effects, and an intuitive user experience.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-3.0+-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## ✨ Features

- 🎨 **Stunning UI** - Modern dark theme with gradient animations
- ⚡ **Lightning Fast** - Powered by Google Gemini 2.5 Flash
- 💬 **Real-time Chat** - Instant AI responses with typing indicators
- 🎭 **Smooth Animations** - Message slides, fade-ins, and interactive effects
- 📱 **Responsive Design** - Works seamlessly on all devices
- 🔒 **Secure** - Environment-based API key management
- 🌈 **Glassmorphism** - Modern blur effects and visual aesthetics

## 🚀 Demo

### Landing Page
- Eye-catching hero section with animated background
- Feature cards showcasing key capabilities
- Smooth navigation to chat interface

### Chat Interface
- Real-time message exchange
- Typing indicators
- Gradient message bubbles
- Auto-scrolling chat window

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Python 3.8 or higher
- pip (Python package manager)
- A Google API key for Gemini AI

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/gemini-chatbot.git
cd gemini-chatbot
```

### 2. Create Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install flask python-dotenv google-generativeai
```

Or use requirements.txt:

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the root directory:

```bash
touch .env
```

Add your Google API key:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

**Get Your API Key:**
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Create a new API key
4. Copy and paste it into your `.env` file

## 📁 Project Structure

```
gemini-chatbot/
│
├── app.py                 # Flask backend application
├── .env                   # Environment variables (API keys)
├── requirements.txt       # Python dependencies
│
├── templates/
│   └── index.html        # Main HTML file with integrated CSS & JS
│
└── README.md             # Project documentation
```

## 🎯 Usage

### 1. Start the Flask Server

```bash
python app.py
```

The application will start on `http://127.0.0.1:5000/`

### 2. Access the Chatbot

Open your web browser and navigate to:
```
http://localhost:5000
```

### 3. Start Chatting

1. Click the **"Start Chatting"** button on the landing page
2. Type your message in the input field
3. Press Enter or click the send button
4. Enjoy intelligent conversations with Gemini AI!

## 🔧 Configuration

### Change Gemini Model

Edit `app.py` to use a different model:

```python
# Current model
model = genai.GenerativeModel("gemini-2.5-flash")

# Alternative models
model = genai.GenerativeModel("gemini-pro")
model = genai.GenerativeModel("gemini-1.5-pro")
```

### Customize UI Colors

Edit the CSS gradient colors in `index.html`:

```css
/* Main gradient */
background: linear-gradient(135deg, #8b5cf6, #ec4899);

/* Change to your preferred colors */
background: linear-gradient(135deg, #your-color-1, #your-color-2);
```

## 📦 Dependencies

```
Flask==3.0.0
python-dotenv==1.0.0
google-generativeai==0.3.2
```

## 🐛 Troubleshooting

### API Key Issues

**Error:** `API key not valid`
- Ensure your API key is correctly set in `.env`
- Verify the key is active in Google AI Studio
- Check for extra spaces or quotes in the `.env` file

### Connection Errors

**Error:** `Failed to connect to server`
- Make sure Flask server is running
- Check if port 5000 is available
- Verify your internet connection

### Module Not Found

**Error:** `ModuleNotFoundError: No module named 'flask'`
```bash
pip install flask python-dotenv google-generativeai
```

## 🎨 Customization

### Add New Features

1. **Chat History:** Store conversations in a database
2. **User Authentication:** Add login/signup functionality
3. **Multiple Conversations:** Support multiple chat threads
4. **Voice Input:** Integrate speech-to-text
5. **File Uploads:** Allow image/document analysis

### Modify Animations

Edit the CSS animations in `index.html`:

```css
@keyframes yourAnimation {
  from { /* start state */ }
  to { /* end state */ }
}
```

## 🌐 Deployment

### Deploy to Heroku

```bash
heroku create your-app-name
git push heroku main
heroku config:set GOOGLE_API_KEY=your_key_here
```

### Deploy to Render

1. Connect your GitHub repository
2. Set environment variables in dashboard
3. Deploy with automatic builds

### Deploy to PythonAnywhere

1. Upload files to PythonAnywhere
2. Set up virtual environment
3. Configure WSGI file
4. Add environment variables

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- **Google Gemini AI** - For the powerful AI model
- **Flask** - For the lightweight web framework
- **Font Awesome** - For the beautiful icons
- **Community** - For inspiration and support

## 📸 Screenshots

### Landing Page
![Landing Page](screenshots/landing.png)

### Chat Interface
![Chat Interface](screenshots/chat.png)

## 🔮 Future Enhancements

- [ ] Add conversation history
- [ ] Implement user authentication
- [ ] Support for image inputs
- [ ] Multi-language support
- [ ] Voice input/output
- [ ] Dark/Light theme toggle
- [ ] Export chat transcripts
- [ ] Custom AI personalities

## ⚠️ Important Notes

- Never commit your `.env` file to version control
- Keep your API key secure and private
- Monitor your API usage to avoid unexpected charges
- The free tier has usage limits - check Google AI Studio for details

## 📞 Support

If you encounter any issues or have questions:
- Open an issue on GitHub
- Check existing issues for solutions
- Contact the maintainer

---

**Made with ❤️ and AI**

*Star ⭐ this repository if you found it helpful!*
