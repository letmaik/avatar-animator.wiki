- Electron app

Browser:
- Capture webcam video
- For each frame:
  - Run facemesh and posenet models
  - Draw vector character
  - Rasterize to bitmap
  - Send bitmap to Node.js
- UI:
  - Current RTMP server address/port
  - Option to change RTMP port
  - Button to start start/stop streaming
  - Vector character selector

Node.js:
- Starts ffmpeg as background process
  - Input: stdin
  - Output: RTMP server in listen mode
- For each frame received from the browser:
  - Send to ffmpeg's stdin

External non-bundled dependencies:
- OBS Studio (connects to ffmpeg's RTMP server)
- Virtual cam plugin for OBS Studio
  - Windows: https://github.com/Fenrirthviti/obs-virtual-cam
  - macOS: https://github.com/johnboiles/obs-mac-virtualcam
  - Linux: https://github.com/CatxFish/obs-v4l2sink