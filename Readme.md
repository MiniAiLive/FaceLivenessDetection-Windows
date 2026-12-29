# MiniAiLive Windows Server SDK: installation and user guide

The MiniAiLive Windows Server SDK runs face detection, face matching, face search, liveness and photo quality checks on your own PC. It includes a web page for testing and an HTTP API for your own software. Photos are sent only to this local server.

## Contents

1. [What you need](#1-what-you-need)
2. [Install](#2-install)
3. [Activate the license](#3-activate-the-license)
4. [Start and stop the server](#4-start-and-stop-the-server)
5. [Use the web page](#5-use-the-web-page)
6. [Use the API](#6-use-the-api)
7. [Settings](#7-settings)
8. [Security and personal data](#8-security-and-personal-data)
9. [Update, move or remove](#9-update-move-or-remove)
10. [Fix problems](#10-fix-problems)

## Quick start

For people who have done this before. The rest of the guide explains each step.

```powershell
cd C:\MiniAiLive\Face-Windows
python -m pip install -r requirements.txt
.\run.bat
```

Send the `MAIMC.` device code it prints to get a license key, paste the `MAI1.` key when asked, then open <http://127.0.0.1:9092>.

## 1. What you need

| Item | Requirement |
|---|---|
| Windows | 64-bit, on an x64 or ARM64 PC |
| Python | 3.10 or later, 64-bit. On an ARM64 PC, use the ARM64 version |
| License key | One for each PC. It starts with `MAI1.` |
| Internet | Only to install Python and Pillow |

If a DLL doesn't load, you may also need the [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## 2. Install

### Step 1: Install Python

Download it from [python.org](https://www.python.org/downloads/windows/). On the first screen of the installer, tick **Add python.exe to PATH**.

Open a new PowerShell window and check it:

```powershell
python --version
```

You should see `Python 3.10` or later.

### Step 2: Put the SDK in a folder

Use a short path without special characters, in a place where you can save files. This guide uses `C:\MiniAiLive\Face-Windows`. Don't use `Program Files`, because the server saves its license and data in its own folder.

The folder must look like this:

```text
Face-Windows\
├── run.bat                  starts the server
├── app.py                   web server and API
├── engine.py                loads the face engine
├── index.html               web page
├── requirements.txt
├── docs.md                  reference for the C library
├── include\miniailive.h
├── lib\
│   └── windows-x64\         use windows-arm64 on an ARM64 PC
│       ├── MiniAiLive.dll
│       └── onnxruntime.dll
└── maidata\
    └── server\
        ├── det.mai
        └── (the other .mai files)
```

### Step 3: Install Pillow

Pillow reads the photos. You only do this once:

```powershell
cd C:\MiniAiLive\Face-Windows
python -m pip install -r requirements.txt
```

## 3. Activate the license

A license key works on one PC only. You need a separate key for each PC.

### Step 1: Get the device code

Start the server in PowerShell:

```powershell
cd C:\MiniAiLive\Face-Windows
.\run.bat
```

It prints a device code that starts with `MAIMC.`:

```text
Device code (send this for your license key):
MAIMC....
```

### Step 2: Request a key

Send the whole device code to MiniAiLive and say which features you need:

| License level | Face matching and search, traits, quality | Liveness |
|---|---|---|
| 0, `RECOGNITION_ONLY` | Yes | No |
| 1, `LIVENESS_ONLY` | No | Yes |
| 2, `RECOGNITION_LIVENESS` | Yes | Yes |

The key must be made for **Windows**. A key for Linux, macOS, Android or iOS is rejected.

### Step 3: Enter the key

Use whichever way is easiest:

- **In the server window:** paste the key when it asks for it, then press Enter.
- **On the web page:** press Enter in the server window to skip the question, open <http://127.0.0.1:9092>, and paste the key in the **License** tab.
- **As a file:** save the key as `license.txt` in the SDK folder, on one line with nothing else in the file. Then restart the server.

The server window shows `License OK` when the key works. The key is saved in `license.txt` and used every time the server starts.

> **Keep a copy of your working key.** When you enter a new key, the server replaces `license.txt` before it checks the key. If the new key is rejected, put your copy back.

## 4. Start and stop the server

**Start:** double-click `run.bat`, or run it in PowerShell. Keep the window open while you use the server.

```text
Activating license.txt …
License OK.
MiniAiLive windows-x64 -> http://127.0.0.1:9092
```

**Stop:** press `Ctrl + C` in that window. If it asks to end the batch job, type `Y`.

**Start with Windows:** press `Win + R`, enter `shell:startup`, and put a shortcut to `run.bat` in the folder that opens. The server then starts each time you sign in.

If the window closes at once, start `run.bat` from PowerShell to see the error, then look in [Fix problems](#10-fix-problems).

## 5. Use the web page

Open <http://127.0.0.1:9092> on the same PC.

| Tab | What to do | What you get |
|---|---|---|
| **Face Detection** | Choose a photo | A box, 29 landmark points, age, gender, head pose and other traits for each face |
| **Quality Assessment** | Choose a photo | A quality score from 0 to 1. Higher is better |
| **1:1 Verification** | Choose two photos | Whether they show the same person |
| **1:N Identification** | Choose a photo | The closest people in your gallery |
| **Gallery** | Enter a name and choose a photo | Saves the person for 1:N Identification |
| **Liveness** | Choose a photo | Whether it shows a real person or a spoof, such as a print or a screen |
| **License** | Paste a key | Your device code and license status |

For 1:N Identification, add people in **Gallery** first.

### How to read the scores

| Check | Passes at | Meaning |
|---|---|---|
| 1:1 and 1:N | 0.70 or higher | Same person |
| Liveness | 0.60 or higher | Real person |

### Photos that work well

- JPEG, PNG or WebP
- One person, looking at the camera, with the whole face visible
- Sharp, evenly lit, and not covered by a mask or hand
- **Upright.** The server ignores the rotation stored in phone photos, so turn sideways photos before you send them

## 6. Use the API

The API is JSON over HTTP at `http://127.0.0.1:9092`. Send photos as base64 text.

| Method | Path | Send | Purpose |
|---|---|---|---|
| POST | `/api/detect` | `image` | Find faces, landmarks, traits and quality |
| POST | `/api/quality` | `image` | Score each face's quality |
| POST | `/api/verify` | `image`, `other` | Compare two photos |
| POST | `/api/liveness` | `image` | Check for a real person |
| POST | `/api/enroll` | `image`, `name` | Add a person to the gallery |
| POST | `/api/identify` | `image` | Search the gallery |
| POST | `/api/gallery` | `{}` | List the people in the gallery |
| POST | `/api/forget` | `id` | Remove one person |
| POST | `/api/clear` | `{}` | Remove everyone. This can't be undone |
| GET | `/api/status` | – | Server and license status |
| GET | `/api/v1/license/device-id` | – | Device code |
| POST | `/api/v1/license/activate` | `license` | Activate a key |

> **Check every reply for `error`.** License and engine errors come back with HTTP status 200, so the status code alone doesn't show whether a call worked.

### Quick test in PowerShell

Change the photo paths to your own:

```powershell
$base = "http://127.0.0.1:9092"

function Photo($path) { [Convert]::ToBase64String([IO.File]::ReadAllBytes($path)) }
function Api($action, $body) {
  Invoke-RestMethod "$base/api/$action" -Method Post -ContentType "application/json" -Body ($body | ConvertTo-Json) |
    ConvertTo-Json -Depth 10
}

(Invoke-RestMethod "$base/api/status").license

$a = Photo "C:\photos\first.jpg"
$b = Photo "C:\photos\second.jpg"

Api detect   @{ image = $a }
Api liveness @{ image = $a }
Api verify   @{ image = $a; other = $b }
Api enroll   @{ image = $a; name = "Ada" }
Api identify @{ image = $b }
```

If you use `curl` in PowerShell, type `curl.exe`. Plain `curl` runs a different command in Windows PowerShell.

### Example: check a visitor in Python

Install the one dependency with `python -m pip install requests`. This saves one person, then checks a new photo. It tests liveness first, because identify does not: a printed photo of a known person could match.

```python
import base64
import requests

BASE = "http://127.0.0.1:9092"


def photo(path):
    with open(path, "rb") as f:
        return base64.b64encode(f.read()).decode()


def call(action, **body):
    reply = requests.post(f"{BASE}/api/{action}", json=body, timeout=60).json()
    if reply.get("error"):
        raise RuntimeError(f"{action}: {reply}")
    return reply


# Do this once for each person
call("enroll", name="Ada", image=photo("ada.jpg"))

# Do this for each visitor
image = photo("visitor.jpg")
live = call("liveness", image=image)

if len(live["faces"]) != 1:
    print("Use a photo with exactly one face")
elif not live["live"]:
    print("Rejected: possible spoof")
else:
    best = call("identify", image=image)["results"][0]["best"]
    if best and best["matched"]:
        print("Welcome", best["name"])
    else:
        print("Unknown person")
```

### Example: compare two photos in Python

```python
import base64
import requests


def photo(path):
    with open(path, "rb") as f:
        return base64.b64encode(f.read()).decode()


result = requests.post(
    "http://127.0.0.1:9092/api/verify",
    json={"image": photo("first.jpg"), "other": photo("second.jpg")},
    timeout=60,
).json()

if result.get("error"):
    print("Error:", result)
elif result["best"] is None:
    print("No face found in one of the photos")
else:
    print("Same person" if result["matched"] else "Different people", result["score"])
```

### What the replies contain

| Call | Main fields |
|---|---|
| detect | `faces`, and `details` with `box`, `confidence`, `landmarks`, `traits` and `quality` for each face |
| quality | `results[].quality.quality` |
| verify | `matched`, `score`, `best`, `pairs`, `threshold` |
| liveness | `live`, and `results[].score` and `results[].live` for each face |
| enroll | `id`, `name`, `count`. Keep the `id` if you may need to remove the person |
| identify | `results[].best` and `results[].matches`, highest score first |

- **`verify`** compares every face in one photo with every face in the other. `matched` is true when any pair matches, so use photos with one person each for identity checks.
- **`identify`** returns the closest person even when nobody matches. Always check `best.matched`.
- **`liveness`** sets the top-level `live` to true only when a face was found and every face is live.
- **`enroll`** saves the largest face in the photo.
- When no face is found, `enroll` returns the error `NO_FACE`. The other calls return an empty `faces` list. `verify` returns one list for each photo.

To call the engine from C or C++ without HTTP, use `include\miniailive.h`. `docs.md` describes every function.

## 7. Settings

**Use another port.** Start the server without `run.bat`:

```powershell
cd C:\MiniAiLive\Face-Windows
python app.py --port 9093
```

**Keep the gallery in another folder:**

```powershell
python app.py --data D:\MiniAiLive-data
```

**Change the pass marks.** Edit `MATCH_THRESHOLD` (0.7) or `SCREEN_THRESHOLD` (0.6) near the top of `engine.py`, then restart the server. A higher number is stricter: fewer false matches, but more real matches refused. Test with your own photos before you change it.

**Start without the license question,** for example from a script:

```powershell
$env:MINIAI_NO_LICENSE_PROMPT = "1"
.\run.bat
```

**Limits:** up to 64 faces in a photo. The server handles one request at a time, and others wait their turn.

## 8. Security and personal data

- **The API has no login.** Any program on the PC can use it, including `/api/clear`. By default it can't be reached from other computers. If you need that, put your own service with a login in front of it.
- **Faces are personal data.** The gallery is saved in the `data` folder without encryption: names and face templates in `gallery.json`, and face photos in `faces`. Limit who can open that folder, and follow the privacy laws that apply to you.
- **Detect, quality, verify and liveness don't save photos.** Only `enroll` does.
- **Treat `license.txt` like a password.** Don't publish it or send it to customers.

## 9. Update, move or remove

**Back up:** copy `license.txt` and the `data` folder.

**Update:** stop the server and back up. Replace the SDK files with the new version, but keep your `license.txt` and `data`. Then start the server and check for `License OK`.

**Move to another PC:** install the SDK there and request a new key with that PC's device code. The old key won't work. Copy the `data` folder if you want to keep the gallery.

**Remove:** stop the server and delete the SDK folder. This also deletes the license and all saved faces.

## 10. Fix problems

| Message or problem | What to do |
|---|---|
| `python` is not recognized | Install Python again and tick **Add python.exe to PATH**, then open a new window |
| `No module named 'PIL'` | Run `python -m pip install -r requirements.txt` |
| `library is missing for windows-x64` | Put `MiniAiLive.dll` and `onnxruntime.dll` in `lib\windows-x64` |
| `server packs are missing from maidata/server` | Put all the `.mai` files in `maidata\server` |
| `MODEL_NOT_LOADED` | A `.mai` file is missing or damaged. Copy them all again |
| `Could not find module` or `[WinError 126]` | Install the Microsoft Visual C++ Redistributable |
| `not a valid Win32 application` or `[WinError 193]` | Python and the DLL don't match. Use 64-bit Python on x64 and ARM64 Python on ARM64 |
| `Activation failed (-7)` or `LICENSE_REJECTED` | The key isn't for this PC, for Windows or for this product. Request a key with this PC's device code |
| `BAD_ARGUMENT` when you activate | The key is incomplete. Copy all of it, starting with `MAI1.` |
| `NOT_LICENSED` | Your license doesn't include this feature. `capability` in the reply shows which one is missing |
| `BAD_REQUEST` | The photo can't be read, or a field is missing. `message` in the reply says more |
| `NO_FACE`, or an empty `faces` list | Use a clear, upright photo with the whole face visible |
| The page doesn't open | Check that the server window is still open. Use `http://127.0.0.1:9092`, not `https` |
| The port is already in use | Close the other server window, or use another port |

### Error codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | No face found |
| `-1` | Wrong value or unknown call |
| `-2` | Buffer too small (C library only) |
| `-3` | Engine not open |
| `-4` | Feature not licensed |
| `-5` | Library or model file missing or not loaded |
| `-6` | The engine couldn't process the photo |
| `-7` | License key rejected |

### Ask for help

Include these details, but **never your license key**:

1. The text in the server window
2. What `http://127.0.0.1:9092/api/status` shows
3. Your Windows version and the output of `python --version`

More information: [docs.miniai.live](https://docs.miniai.live) and [miniai.live](https://miniai.live)

## About MiniAiLive
[MiniAiLive](https://www.miniai.live/) is a leading AI solutions company specializing in computer vision and machine learning technologies. We provide cutting-edge solutions for various industries, leveraging the power of AI to drive innovation and efficiency.

## Contact US
For any inquiries or questions, please contact us on [WhatsApp](https://wa.me/+19162702374).

<p align="center">
<a target="_blank" href="https://t.me/assam38"><img src="https://img.shields.io/badge/telegram-@MiniAiLive-blue.svg?logo=telegram" alt="www.miniai.live"></a>&emsp;
<a target="_blank" href="https://wa.me/+19162702374"><img src="https://img.shields.io/badge/whatsapp-MiniAiLive-blue.svg?logo=whatsapp" alt="www.miniai.live"></a>&emsp;
</p>
