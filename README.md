# Desktop Clap → Jarvis-Style Welcome

A Python-based desktop automation script that listens to your default microphone and triggers a Jarvis-style welcome sequence when it detects a **double clap**.

The script can automatically open Spotify, Chrome windows, Claude, Tasaradar, and Cursor, along with playing a personalized ElevenLabs welcome voice.

All configuration and behavior settings can be customized directly from the constants at the top of `jarvis.py`.

## Step 1: Install Dependencies

Open your terminal in the project directory and run:

```bash
python -m pip install -r requirements.txt
```

## Step 2: Configure Environment Variables

Create a `.env` file in the same directory as `jarvis.py`.

Add the following variables:

### Required Variables

| Variable | Description |
|---|---|
| `ELEVENLABS_API_KEY` | Your ElevenLabs API key. |
| `ELEVENLABS_VOICE_ID` | Your preferred ElevenLabs voice ID. |

If these variables are not configured, the welcome voice will be skipped while other automation features can still work.

### Optional Variables

| Variable | Description |
|---|---|
| `ELEVENLABS_MODEL_ID` | TTS model. Default: `eleven_multilingual_v2`. |
| `ELEVENLABS_OUTPUT_FORMAT` | Audio output format, such as `pcm_24000`. |
| `ELEVENLABS_PCM_SAMPLE_RATE` | Custom PCM sample rate. |
| `JARVIS_WELCOME_CACHE_DIR` | Directory for cached welcome audio. |
| `JARVIS_INPUT_DEVICE` | Select a microphone using its device index or name. |
| `CLAUDE_CODE_URL` | URL opened for Claude in Chrome. |
| `TASARADAR_URL` | URL opened for Tasaradar. |
| `CHROME_NEW_WINDOW_WAIT_S` | Waiting time for new Chrome windows. |
| `CHROME_WINDOW_WIDTH` | Chrome window width. |
| `CHROME_WINDOW_HEIGHT` | Chrome window height. |

### Example `.env` Configuration

```env
ELEVENLABS_API_KEY=your_key_here
ELEVENLABS_VOICE_ID=your_voice_id_here
```

## Step 3: Run the Application

Execute the following command:

```bash
python jarvis.py
```

Allow microphone access if Windows requests permission.

The application will start listening for double-clap detection.

To stop the application, press:

```text
Ctrl + C
```

## Step 4: Customize Detection Settings

Open `jarvis.py` and modify the constants at the top of the file.

| Constant | Description |
|---|---|
| `SPIKE_RATIO` | Controls clap detection sensitivity. |
| `COOLDOWN_S` | Minimum delay between detected claps. |
| `BLOCK_MS` | Controls audio processing block duration. |
| `MIN_RMS` | Minimum audio loudness threshold. |
| `SAMPLE_RATE` | Audio sampling rate. Default: `44100`. |

You can adjust these settings to improve detection accuracy and reduce false triggers.

## Step 5: Troubleshooting

**Microphone Not Working**

The script automatically checks the default Windows microphone and can select the loudest working input if the default microphone is silent.

To select a specific microphone, configure `JARVIS_INPUT_DEVICE` in your `.env` file.

To view available microphones, run:

```bash
python -c "import sounddevice as sd; print(sd.query_devices())"
```

**PortAudio or Audio Errors**

Update your audio drivers or try changing `SAMPLE_RATE` to `48000`.

**Double Clap Not Detected**

Reduce `SPIKE_RATIO` slightly or clap closer to your microphone.

**False Clap Detection**

Increase `SPIKE_RATIO` or `COOLDOWN_S`.

**Welcome Voice Not Working**

Verify that `ELEVENLABS_API_KEY` and `ELEVENLABS_VOICE_ID` are correctly configured in your `.env` file, then restart the terminal.

---

**Note:** Keep your API keys private and never upload your `.env` file to a public GitHub repository.
