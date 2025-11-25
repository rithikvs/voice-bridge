## Environment Setup for SOS SMS

Create a `.env` file in `server/` with your Twilio credentials and phone numbers:

```
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_FROM_NUMBER=+15551234567
EMERGENCY_DEFAULT_TO=+15557654321
PORT=4000
```

Run both frontend and backend:

```
npm run dev
```

This starts React on port 3000 and the API on port 4000 (via proxy).

# Accessibility Web Application

A comprehensive web application designed specifically for speech and hearing impaired individuals, with support for Indian regional languages.

## Features

### 🗣️ Text-to-Speech
- Convert text to speech in 13 Indian regional languages
- Adjustable speech rate, pitch, and volume
- Predefined quick messages for common scenarios
- Support for Hindi, Bengali, Telugu, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu, and English

### 🎤 Speech-to-Text
- Real-time speech recognition
- Support for Indian regional languages
- Transcription history with local storage
- Copy transcribed text to clipboard
- Convert transcribed text back to speech

### 🚨 SOS Emergency
- Emergency trigger with location sharing
- Customizable emergency contacts
- Auto-call and auto-SMS features
- Pre-recorded emergency audio messages
- Location detection and sharing

### 🤟 Sign Language Detection
- Real-time hand gesture recognition using MediaPipe Hands
- Support for common sign language gestures
- Visual feedback with hand landmark tracking
- Confidence scoring for detected gestures
- Support for gestures like Thumbs Up, Peace Sign, Pointing, OK, and more

## Supported Languages

| Language | Native Name | Code |
|----------|-------------|------|
| Hindi | हिंदी | hi-IN |
| Bengali | বাংলা | bn-IN |
| Telugu | తెలుగు | te-IN |
| Marathi | मराठी | mr-IN |
| Tamil | தமிழ் | ta-IN |
| Gujarati | ગુજરાતી | gu-IN |
| Kannada | ಕನ್ನಡ | kn-IN |
| Malayalam | മലയാളം | ml-IN |
| Punjabi | ਪੰਜਾਬੀ | pa-IN |
| Odia | ଓଡ଼ିଆ | or-IN |
| Assamese | অসমীয়া | as-IN |
| Urdu | اردو | ur-IN |
| English (India) | English | en-IN |

## Supported Sign Language Gestures

The sign language detection feature supports the following gestures:

| Gesture | Description | Detection Method |
|---------|-------------|------------------|
| Thumbs Up | Thumb pointing up, other fingers closed | Thumb position and finger states |
| Thumbs Down | Thumb pointing down, other fingers closed | Thumb position and finger states |
| Peace Sign | Index and middle fingers extended | Finger extension detection |
| Point/One | Only index finger extended | Single finger detection |
| Three | Index, middle, and ring fingers extended | Multiple finger detection |
| Four | All fingers except thumb extended | Finger pattern recognition |
| Five/Open Hand | All fingers extended | Full hand open detection |
| Fist | All fingers closed | Closed hand detection |
| OK Sign | Thumb and index finger forming circle | Distance-based detection |
| Help | Open hand with palm facing up | Hand orientation detection |
| Thank You | Fingers touching chin area | Position-based detection |

## Technology Stack

- **Frontend**: React 18 with TypeScript
- **UI Framework**: Material-UI (MUI)
- **Routing**: React Router DOM
- **Speech API**: Web Speech API (Speech Synthesis & Recognition)
- **Computer Vision**: MediaPipe Hands for gesture recognition
- **Styling**: Emotion (CSS-in-JS)

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd accessibility-web-app
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Building for Production

```bash
npm run build
```

## Usage Guide

### Text-to-Speech

1. **Select Language**: Choose your preferred Indian regional language from the dropdown
2. **Enter Text**: Type or paste the text you want to convert to speech
3. **Adjust Settings**: Modify speech rate, pitch, and volume as needed
4. **Speak**: Click the "Speak" button to hear the text
5. **Quick Messages**: Use predefined messages for common scenarios

### Speech-to-Text

1. **Select Language**: Choose the language you'll be speaking in
2. **Start Listening**: Click "Start Listening" to begin speech recognition
3. **Speak Clearly**: Speak into your microphone
4. **View Results**: See real-time transcription in the text area
5. **Manage History**: Access previous transcriptions from the history panel

### SOS Emergency

1. **Set Up Contacts**: Add emergency contacts with phone numbers
2. **Configure Settings**: Enable/disable auto-location, auto-call, and auto-SMS
3. **Customize Message**: Set your preferred emergency message
4. **Trigger SOS**: Click the emergency button when help is needed
5. **Location Sharing**: Your location will be automatically shared with emergency contacts

## Browser Compatibility

This application uses the Web Speech API, which is supported in:
- Chrome (recommended)
- Edge
- Safari (limited support)
- Firefox (limited support)

**Note**: For best experience, use Chrome browser as it has the most comprehensive support for speech recognition and synthesis.

## Accessibility Features

- **High Contrast**: Clear visual design with good contrast ratios
- **Keyboard Navigation**: Full keyboard accessibility
- **Screen Reader Support**: Proper ARIA labels and semantic HTML
- **Large Buttons**: Easy-to-tap buttons for mobile users
- **Clear Typography**: Readable fonts and appropriate sizing

## Security Considerations

- **Local Storage**: Transcription history is stored locally in the browser
- **No Server Communication**: All processing happens client-side
- **Location Permissions**: Location access is requested only when needed
- **HTTPS Required**: Speech recognition requires secure context (HTTPS)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please contact the development team.

---

**Note**: This application is designed to assist speech and hearing impaired individuals but should not replace professional medical or emergency services. Always ensure you have proper emergency contacts and procedures in place. 