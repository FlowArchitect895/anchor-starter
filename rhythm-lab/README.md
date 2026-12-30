# Rhythm Lab

Make your own music, starting from a beat you tapped on a table.

## The tools

### Sonic Pi
- **What it is:** a free music app where typed words become sound. `play 60` plays a note.
- **How it works:** you put a few lines in the window and press Run. Change a line and the beat changes.
- **How it connects:** Anchor writes the lines into a file. You copy them into Sonic Pi. There's a version that runs in your browser, so you can start without installing anything.
- **Official site:** https://sonic-pi.net
- **Code:** https://github.com/sonic-pi-net/sonic-pi

### Audacity
- **What it is:** a free sound recorder and editor.
- **How it works:** press record, say your words, cut out what you don't want, save it as a sound file.
- **How it connects:** Anchor can't hear you. You record here, on your everyday computer, and save the file into `work`.
- **Official site:** https://www.audacityteam.org
- **Code:** https://github.com/audacity/audacity

### LMMS
- **What it is:** a free app for building a whole song, with drums, bass and melody.
- **How it works:** you stack sounds in rows and place them along a timeline.
- **How it connects:** Anchor can write a MIDI file, which is a list of notes. In LMMS, import that file and pick the sounds you like.
- **Official site:** https://lmms.io
- **Code:** https://github.com/LMMS/lmms

## For the agent

1. Ask what I want this lab to become: a place for beats, for lyrics, for whole songs, or something else. Keep to that.
2. Start with Sonic Pi in the browser. Install nothing on the first day.
3. Ask me to tap a beat and describe it: slow, heavy, restless, or my own word. Ask for the words that came out while I was humming.
4. Write a short beat for Sonic Pi in `work/first-beat.rb`, under 20 lines, with a plain comment on the lines I can change.
5. Keep my words exactly as they are. Show two ways to lay them over eight bars.
6. Suggest Audacity only when I want to record, and LMMS only when I want a full song. For LMMS, write `work/first-beat.mid`.

**Check:** I press Run and hear the beat. If I don't, fix it with me one step at a time.

If it doesn't feel right in my body, my body wins.
