# EchoOTP

An offline OTP blocking simulator. It filters only the alerts generated inside this page. It cannot inspect real messages, determine whether a code is authentic, or block phone notifications.

Open `index.html` in a browser, keep the dummy number, and press **Start**. Change filters during playback to compare the results.

- **Block all** hides and mutes every new simulated alert.
- **Limit repeats** allows a code when at least 30 seconds have passed since the last displayed code.
- **Allow all** displays each code.

The counters track shown and blocked alerts. Only the latest three visible codes remain on screen. Stop ends the run. Start resets the counters and cooldown. Clear also removes the preview number. Switching tabs stops playback.

No installation, network connection or API keys are required.
