# Time Chime

Time Chime is a specialized clock web application designed for people with perfect pitch (or those training it). Instead of displaying the time, it plays a soft, short chime every 15 minutes.

The pitch starts at **C2** at 6:00 AM and increases by **50 cents** (a quarter tone) every 15 minutes, spanning almost 4 octaves before resetting at 6:00 AM the next day.

## Features

- **Audible Timekeeping**: Marks every 15 minutes with a unique pitch.
- **Synthesized Audio**: High-quality web audio synthesis (no samples).
- **5 Chime Presets**: Sine, Triangle, Electric Piano, Sawtooth, and Square.
- **Customization**:
  - Volume control with mute.
  - **Mute Schedule**: Automatically mute the clock during specific hours (e.g., sleep time).
  - **Repeat Chime**: Option to repeat the chime once after a 10-second delay.
- **Visuals**:
  - Minimalist, modern interface with "breathing" background.
  - Light, Dark, and System theme support.
  - Pitch Legend to see which note corresponds to each hour.

## Usage

### Running Locally (macOS)
1. Navigate to the `dist` folder.
2. Double-click **Start Clock.command**.
3. The app will open in your default browser.

### Running from Source
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```

## Building
To create the standalone single-file version:
```bash
npm run build
```
The output will be in `dist/index.html`.

## Credits

Created with **Google Antigravity**.
