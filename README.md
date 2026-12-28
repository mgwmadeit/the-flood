# The Flood: audio fingerprinting for a music catalog

Finds out whether a beat is **already on a YouTube channel**, even if it was re-encoded, tagged or renamed.

I'm a producer with a big beat folder and a channel full of old uploads under different titles. File names couldn't tell me what was already posted, so this checks by sound. It is the duplicate-check engine from The Flood, my automated YouTube uploader (the rest of the app is private).

## How it works
| Script | Method |
|---|---|
| `fingerprint.py` | Shazam-style landmarks: spectral peaks, hashed in pairs, then counted where they line up at one time offset |
| `dedupe.py` | Harmony (chroma) similarity, slid across each channel track and confirmed on extra slices |
| `verify_pair.py` | Second opinion on one suspected pair: aligns by harmony, then compares the full sound texture |

## Results
- On my own channel, re-uploads scored **500+** aligned hashes. Different beats topped out at **85**.
- On a synthetic check (one track trimmed, with noise added), the copy scored **655** and an unrelated track scored **1**.

## Run it
```
pip install -r requirements.txt
# put the channel's audio in channel_audio/<video_id>.mp3
python fingerprint.py my_beat.mp3
```

**Stack:** Python, NumPy, SciPy, librosa
