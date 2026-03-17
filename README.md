# 📧 Voice Email Assistant

A beautiful, fully voice-controlled email system designed for visually impaired users.

## ✨ Features

- 🎤 **Fully Voice Controlled** - Everything works through voice commands
- 🎨 **Modern Web Interface** - Beautiful, responsive design
- 📧 **Multi-Provider Support** - Gmail, Outlook, Yahoo
- 🔊 **Text-to-Speech** - Audio feedback for all actions
- 📬 **Inbox Management** - Check and read emails
- ✉️ **Email Composition** - Send emails with voice
- 🔒 **Advanced Security** - Encrypted credential storage, rate limiting, security logs
- 🛡️ **Privacy Controls** - Customizable privacy settings, data clearing, activity masking

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the Application

**Web Version (Recommended):**
```bash
python app.py
```
Then open your browser to: `http://localhost:5000`

**Console Version:**
```bash
python miniprojectfinal.py
```

**GUI Desktop Version:**
```bash
python miniprojectfinal_gui.py
```

## 🎙️ Voice Commands

- Say **"Compose"** - Send an email
- Say **"Inbox"** - Check your emails
- Say **"Stop"** or **"Exit"** - Stop voice control

## 🔐 Email Setup

### Gmail Users
1. Enable 2-Factor Authentication
2. Generate App Password at: https://myaccount.google.com/apppasswords
3. Use the App Password (not your regular password)

### Outlook/Hotmail Users
- Use your regular password

### Yahoo Users
1. Generate App Password at: https://account.yahoo.com/account/security
2. Use the App Password

## 📁 Project Structure

```
├── app.py                      # Flask web server
├── miniprojectfinal.py         # Console version
├── miniprojectfinal_gui.py     # Desktop GUI version
├── templates/
│   └── index.html             # Web interface
├── static/
│   ├── style.css              # Styling
│   ├── script.js              # Frontend logic
│   └── audio/                 # Generated speech files
└── requirements.txt           # Dependencies
```

## 🎯 Usage

### Web Interface
1. Click "Start Voice Control" button
2. Say your commands clearly
3. Follow voice prompts
4. Or use the visual buttons and forms

### Voice-Guided Composition
1. Say "Compose"
2. Speak your message
3. Say recipient email (e.g., "john at gmail dot com")
4. Say your email
5. Type password when prompted
6. Say subject
7. Email sent!

### Voice-Guided Inbox
1. Say "Inbox"
2. Say your email
3. Type password when prompted
4. Listen to your emails

## 🔒 Security & Privacy Features

### Security Features
- **Encrypted Credential Storage** - Save passwords securely with AES encryption
- **Master Password Protection** - Access credentials only with master password
- **Rate Limiting** - Prevents brute force attacks (max 3 attempts)
- **Security Logging** - Track all authentication attempts and activities
- **Email Validation** - Validates email format before processing
- **Session Management** - Automatic session timeout after 30 minutes

### Privacy Features
- **Email Masking** - Hide email addresses in logs (e.g., jo**@gmail.com)
- **Auto Clear Logs** - Automatically delete logs after session
- **Credential Management** - Save/load/clear credentials on demand
- **Privacy Report** - View what data is stored
- **Complete Data Wipe** - Delete all stored data with one click
- **Customizable Settings** - Control what gets saved and logged

### How to Use Security Features

1. **Save Credentials Securely:**
   - Click "Privacy & Security" button
   - Go to "Credentials" tab
   - Enter email, password, and create a master password
   - Click "Save Credentials"

2. **Load Saved Credentials:**
   - Enter email and master password
   - Click "Load Credentials"
   - Password will be decrypted automatically

3. **Privacy Settings:**
   - Toggle settings like "Save Credentials", "Log Activities"
   - Enable "Mask Emails" to hide email addresses in logs
   - Enable "Auto Clear Logs" for automatic cleanup

4. **View Security Logs:**
   - Check "Security Logs" tab to see all activities
   - Monitor login attempts and email operations

5. **Privacy Report:**
   - View what data is currently stored
   - See active privacy settings
   - Check temporary files count

6. **Clear All Data:**
   - Use "Clear All Data" button to wipe everything
   - Removes credentials, logs, settings, and temp files

## 🛠️ Troubleshooting

**Microphone not working?**
- Check microphone permissions
- Ensure PyAudio is installed correctly

**Login failed?**
- Gmail/Yahoo: Use App Password, not regular password
- Check email and password are correct
- Too many attempts? Wait a few minutes (rate limiting)

**Speech not working?**
- Check internet connection (Google TTS requires internet)
- Ensure speakers/headphones are connected

**Credentials not loading?**
- Verify master password is correct
- Ensure credentials were saved with same email

## 📝 License

MIT License - Feel free to use and modify!

## 👥 Credits

Built for accessibility and ease of use for visually impaired users.
