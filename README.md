# AutoClicker-NoAds
Title says it all, fuck ads

Crosshair Clicker is a rootless Android auto-clicker (Android 8.0 or newer) that places a draggable crosshair and a floating control bar over other apps and games. Its Accessibility Service is configured strictly to perform tap gestures at your crosshair's coordinates and does not read screen text, passwords, or personal data.

​1. Install the App
​1. Download the app-debug.apk file to your phone (if it came inside the CrosshairClicker-debug-apk zip archive, unzip it first using your phone's Files app).
​2. Tap app-debug.apk to start the installation.
​3. If Android asks for permission to sideload apps, tap Settings, turn on Allow from this source (or Install unknown apps) for your browser or Files app, then go back and tap Install.
​4. Open Crosshair Clicker from your app drawer once installation finishes.  
​2. Enable Required Permissions
​Inside the Required Permissions card on the home screen, tap Enable next to each item:
​1. Display Over Other Apps: Find Crosshair Clicker in the list and toggle it on so the floating bar and crosshair can appear over other apps.
​2. Accessibility Service: Open Accessibility settings, select Crosshair Clicker Tap Service, and turn it on.
​Android 13+ note: If the toggle is greyed out after sideloading, open Settings > Apps > Crosshair Clicker > 3-dot menu (⋮) > Allow restricted settings, then return to Settings > Accessibility and turn Crosshair Clicker Tap Service on. (On some manufacturer skins, the Allow restricted settings option usually appears at the bottom of the App Info page instead of the 3-dot menu.)
​3. Notifications (Stop button) (Android 13+ only, optional): Tap Enable and allow notifications so you get a quick Stop & Close button in your notification shade while the overlay is running.  
​3. Configure Your Settings (Optional)
​You can set up your click behavior right in the main menu before launching the overlay:
​Click Interval: Type a number and pick ms, sec, or min, or tap a quick preset (100 ms, 500 ms, 1 sec, 5 sec, 10 sec). The default is 500 ms (2 taps/sec), and the minimum safe interval is 30 ms.
​Click Behavior:
​Tap Hold Duration (ms): How long each tap is held down (10–5000 ms; default 50 ms). If longer than your interval, it automatically trims down so taps fit cleanly.
​Run Until Stopped (Infinite): Enabled by default. Turn it off to reveal Stop After N Clicks (default 100).
​Random Timing Jitter (± ms): Adds optional random variation to the delay between taps (default 0).
​Random Offset Jitter (± px): Adds optional random pixel offset around the crosshair center (default 0).
​Crosshair Appearance: Drag the Size slider (36–100 dp; default 56 dp) and Idle Opacity slider (25%–100%; default 90%).
​Save Settings: Saves your preferences immediately—and if the floating overlay is already open, updates it live.  
​4. Start Using the Floating Overlay & Crosshair
​1. Tap Show Floating Overlay (it turns into Hide Floating Overlay while active) and switch to the app or game you want to tap.
​2. Drag the crosshair directly onto the exact spot you want tapped; the center dot marks the exact tap point.
​3. Drag the control bar anywhere out of the way using the six-dot grip handle on the left.
​4. Tap the green Play button to start clicking (it turns red with a Pause icon while active) and tap it again to stop.  
​Overlay Bar Controls
​Grip Handle (⋮⋮): Drag the floating bar anywhere on screen.
​Play / Pause: Start or stop auto-clicking (resets the tap counter to 0 taps each time you press Play).
​Interval & Tap Counter: Displays your current interval (e.g., 500ms) and live tap count.
​Lock / Unlock (Padlock): Locks the crosshair in place and lets normal touches pass through it so you don't accidentally drag it. While actively clicking, it locks automatically (stop clicking first to unlock).
​Center (Target): Moves the crosshair back to the center of the screen—handy after rotating your phone.
​Settings (Gear): Opens a quick menu right over your current app where you can type a new interval, tap ms to cycle units (ms / sec / min), press Apply, pick a preset (100ms, 500ms, 1s, 5s), or nudge the interval with −100 / +100 ms buttons.
​Minimize (−): Collapses the bar into a small draggable circle. Tap the circle to expand it again.
​Close (✕): Stops clicking and shuts down the overlay completely.  
​Crosshair Colors
​Cyan solid ring: Unlocked and ready to drag.
​Amber dashed ring: Locked in place (touches pass through to the app underneath).
​Red ring with white center dot: Actively clicking (shows a white ripple pulse on every tap).  
​5. Safety & Troubleshooting
​Emergency stop: Pull down your notification shade and tap Stop & Close on the Crosshair Clicker Active notification, or turn off your screen—clicking stops automatically when the screen locks.
​Saved positions: The app remembers where you last placed the crosshair and floating bar the next time you open the overlay.
​Taps stopped or "Gesture dispatch failed": Android occasionally pauses background Accessibility services after updates or aggressive battery optimization. Re-open Settings > Accessibility > Crosshair Clicker Tap Service, toggle it off and back on, and consider setting the app's battery usage to Unrestricted in App Info.
​Play button does nothing / "Enable Accessibility" message: Double-check that Crosshair Clicker Tap Service is turned on in Accessibility Settings.
  
