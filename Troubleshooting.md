# Troubleshooting

## App Won't Start

### "MeetingRecorder is damaged and can't be opened"
Run in Terminal:
```bash
xattr -cr /Applications/MeetingRecorder.app
```
Then try opening again.

### "MeetingRecorder cannot be opened because it is from an unidentified developer"
1. Right-click on the app
2. Select "Open"
3. Click "Open" in the dialog

---

## Recording Issues

### Only my voice is recorded, can't hear the other person
You need to grant Screen Recording permission:
1. System Settings → Privacy & Security → Screen Recording
2. Enable MeetingRecorder
3. **Restart the app**

### Recording doesn't start automatically
1. Check Settings → make sure "Show recording prompt" or "Auto-start recording" is enabled
2. Make sure you're using a supported calling app

### Poor recording quality
Check that your microphone is working correctly in System Settings → Sound → Input.

---

## Transcription Issues

### "Transcription limit reached"
The free limit is 5 transcriptions per month. The reset date is shown in Settings → Transcription.

### Transcription is empty or incorrect
- Make sure the recording contains speech
- Check the audio quality
- Try transcribing a different recording

### Transcription is stuck
Long recordings may take several minutes to transcribe. If stuck for more than 5 minutes — check your internet and try again.

---

## Other Issues

### App doesn't appear in menu bar
1. Check that the app is running (Activity Monitor → MeetingRecorder)
2. Try restarting the app
3. Check if the icon is hidden (if you have many menu bar icons)

### How do I completely uninstall the app?
1. Delete `/Applications/MeetingRecorder.app`
2. Delete preferences: `~/Library/Preferences/com.meetingrecorder.app.plist`
3. Recordings in `~/Documents/MeetingRecordings/` can be kept or deleted

---

Problem not solved? [Create an issue](https://github.com/emishin/meetingrecorder-updates/issues/new?template=bug_report.md) with a description of the problem.
