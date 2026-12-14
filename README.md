# scratch-buddy

ON THE IPAD
- Tap "Start camera" and allow the camera when asked.
- Tap Share, then "Add to Home Screen", to open it like an app.
- It only watches while it is on screen. Leave it open, or use Split View / Slide Over
  next to the notes app. If you switch away or the screen locks, it pauses and says so.
- No sound, or too quiet? Preferences > Alarm volume has five levels (Soft to Very loud) and a
  "Try it" button. The louder levels beep two or three times. Also turn the iPad's own volume up
  and make sure it isn't muted.

LYING DOWN
- If it can't find a face, it also tries the picture turned a quarter, half and three-quarter turn.
  When one of those works, it shows the picture the right way up (with a small "Picture turned
  upright" note) and watches that way. When you sit up again it switches back by itself.
- It still needs to see the face, so not buried in a pillow, and the hand needs to be in view.

KEEPING THE DEVICE COOL
- It looks about 4-5 times a second while nothing is happening, and about 7-10 times a second
  while a hand is in view. The camera picture itself is drawn by the browser, which is cheap.
- Turn off "Keep the screen awake" in Preferences if you'd rather save battery (the screen may then lock).

ON A WINDOWS LAPTOP
- Open the same address in Chrome or Edge. No Python, nothing to install.

WHAT IT LOADS FROM THE INTERNET (never your video)
- The tracking library, from cdn.jsdelivr.net
- Two small model files (about 8 MB, remembered after the first time), from huggingface.co,
  with storage.googleapis.com as a backup. To serve them yourself instead, put
  hand_landmarker.task and blaze_face_short_range.tflite in a folder called "models"
  next to index.html.
- Fonts, from fonts.googleapis.com

IF IT WON'T START
- "Camera permission is off": allow the camera for this site in the browser's settings.
- "Couldn't get Buddy ready": it needs internet the first time. Check the connection and tap Try again.
