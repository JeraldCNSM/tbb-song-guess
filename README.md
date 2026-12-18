# Battle Bricks Song Guess (v2.2)

Hear a tiny clip of a The Battle Bricks song (57 boss themes from The_Nora's "The Battle Bricks Boss OST" YouTube playlist) and guess which one it is. The clip starts at 0.1 seconds and gets longer each time you ask for more: 0.1s, 1s, 5s, 8s, then 15s.

The whole game is one file: `index.html`. It needs to be opened from a web address, not straight from a file, because YouTube usually refuses to play videos on a page that was opened as a file.

## Put it online for free (GitHub Pages, works from a phone)

1. Download `index.html` to your phone or PC.
2. Go to github.com and sign in (a free account is fine).
3. Tap **+**, then **New repository**. Name it `tbb-song-guess`, leave it **Public**, tick **Add a README file**, and tap **Create repository**.
4. In the new repo, tap **Add file**, then **Upload files**. Pick `index.html` and tap **Commit changes**.
5. Open **Settings**, then **Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then **Save**.
6. Wait about a minute, then open https://jeraldcnsm.github.io/tbb-song-guess/.
7. Check the bottom of the Settings tab says **v2.2**. If you upload a new version later and still see the old one, refresh the page (Ctrl+F5 on PC).

Free GitHub accounts need the repo to be public for Pages to work.

## Try it on a Windows PC first (optional)

Open PowerShell in the folder with `index.html` and run:

```
py -m http.server 8000
```

Then open http://localhost:8000 in Chrome. Press Ctrl+C in PowerShell to stop it.

## What's in it

- **Modes:** Endless, 10 Rounds, 3 Lives
- **Clip steps:** 0.1s (10 points), 1s (6), 5s (4), 8s (2), 15s (1). Tap **+** to go to the next step. A streak of 3 or more adds bonus points.
- **Start point:** the beginning of the song, or a random spot in it
- **Guessing:** a searchable song list with pictures
- **Hint** shows a clue for half points. **Skip** shows the answer.
- After you guess, the cover lifts and the real video plays (5s, 8s, 15s or the full song)
- **Songs tab:** turn songs on or off, or add any YouTube link with your own name for it
- **Stats tab:** games played, accuracy, best streak, best scores and your toughest songs
- Everything is saved in your browser only

## If a song won't play

Some videos can't be played inside other websites. The game skips them and marks them **WON'T PLAY** in the Songs tab. Tap **RETRY BROKEN** to try them again, or add a different upload of that song with **Add a song**.
