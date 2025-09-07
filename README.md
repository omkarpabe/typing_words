# Musical Typing Game 🎹⌨️

A dynamic typing game that combines keyboard practice with musical sounds, featuring real-time word generation from external APIs.

## 🎯 Features

### Core Gameplay
- **Musical Typing**: Each keystroke plays a musical note using Tone.js
- **Dynamic Words**: Real-time word generation from multiple APIs
- **Difficulty Levels**: Easy, Medium, and Hard with appropriate word lengths
- **Scoring System**: Points based on accuracy and word completion
- **Real-time Stats**: WPM, accuracy, and score tracking

### Advanced Features
- **API Integration**: Wordnik API and Random Words API for fresh vocabulary
- **Smart Caching**: Local word caching for improved performance
- **Fallback System**: Graceful degradation when APIs are unavailable
- **Visual Feedback**: Color-coded keys and word highlighting
- **Source Tracking**: Shows whether words come from APIs or fallback

## 🚀 Getting Started

### Prerequisites
- Python 3.x (for local server)
- Modern web browser with Web Audio API support

### Installation
1. Clone or download the project files
2. Navigate to the project directory
3. Start a local server:
   ```bash
   python -m http.server 3000
   ```
4. Open your browser and go to `http://localhost:3000`

## 🎮 How to Play

1. **Select Difficulty**: Choose Easy, Medium, or Hard
2. **Click Start**: Begin the typing challenge
3. **Type Words**: Use your keyboard to type the displayed words
4. **Press Space**: Complete each word and move to the next
5. **Listen**: Enjoy musical feedback for each keystroke

### Keyboard Layout
- **A-L Keys**: Primary typing keys with musical notes
- **Full Keyboard**: All letters supported with sound feedback
- **Space**: Word completion
- **Visual Feedback**: Keys light up when pressed

## 🎵 Audio Features

- **Tone.js Integration**: Professional web audio synthesis
- **Musical Scale**: Each key mapped to specific musical notes
- **Correct/Incorrect Feedback**: Different tones for right/wrong keystrokes
- **Dynamic Range**: Multiple octaves for varied sound experience

## 🌐 API Integration

### Primary APIs
- **Wordnik API**: High-quality dictionary words with definitions
- **Random Words API**: Backup word source

### Word Sources
- 🟢 **API Sources**: Live words from external services
- 🔴 **Fallback**: Local word lists when APIs unavailable
- 🟡 **Loading**: Real-time API fetching indicator

## 📊 Statistics

- **Score**: Points earned from completed words
- **Accuracy**: Percentage of correct keystrokes
- **WPM**: Words per minute calculation
- **Time**: Countdown timer (60 seconds default)
- **Source**: Current word origin tracking

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Structure and layout
- **CSS3**: Styling with glassmorphism effects
- **JavaScript**: Game logic and API integration
- **Tone.js**: Web Audio API wrapper for sound synthesis
- **Fetch API**: External API communication

### File Structure
```
keyboard_drum/
├── index.html          # Main game file
├── style.css           # Styling and animations
├── background.jpg      # Background image
├── sounds/             # Local audio files (legacy)
│   ├── boom.wav
│   ├── clap.wav
│   ├── hihat.wav
│   ├── kick.wav
│   ├── openhat.wav
│   ├── ride.wav
│   ├── snare.wav
│   ├── tink.wav
│   └── tom.wav
└── README.md           # This file
```

## 🎨 Customization

### Difficulty Settings
- **Easy**: 3-4 letter words
- **Medium**: 5-7 letter words  
- **Hard**: 8-12 letter words

### Audio Configuration
- Modify note mappings in the `noteMap` object
- Adjust Tone.js synthesizer settings
- Change octave ranges for different difficulty feedback

## 🔧 Development

### Local Development
1. Make changes to HTML, CSS, or JavaScript files
2. Refresh browser to see updates
3. Use browser developer tools for debugging
4. Check console for API usage statistics

### API Configuration
- Wordnik API key included (limited usage)
- Fallback words ensure game always works
- Cache system reduces API calls

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Add new word sources
- Improve audio synthesis
- Enhance visual effects
- Optimize performance

## 🎯 Future Enhancements

- [ ] Multiplayer support
- [ ] Custom word lists
- [ ] Achievement system
- [ ] Sound theme selection
- [ ] Mobile responsive design
- [ ] Leaderboard integration

---

**Enjoy typing with music! 🎵⌨️**