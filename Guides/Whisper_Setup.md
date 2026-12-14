# Whisper Setup

Install Whisper (speech-to-text) on your laptop and check that it works.

**Everyone does every step on their own laptop.** At the end, one teammate opens the PR.

1. [Make a branch](#1-make-a-branch)
2. [Add three files](#2-add-three-files)
3. [Run it: it fails](#3-run-it-it-fails)
4. [Make a `.venv`](#4-make-a-venv)
5. [Run it again: it works](#5-run-it-again-it-works)
6. [Commit, then one PR](#6-commit-then-one-pr)

---

## 1. Make a branch

1. In GitHub Desktop, switch to `main`, click **Fetch origin**, then **Pull origin** if it appears. `s1_discover.py` and `s2_download.py` should be in `phase_0_command_line_search/`.
2. **Current Branch → New Branch**: name it `whisper-setup-yourname` (like `whisper-setup-sam`), based on `main`. Don't publish it.

## 2. Add three files

At the end of this step your repo will have 3 new files:

```text
your-repo/
  requirements.txt                 ← new
  phase_0_command_line_search/
    check_whisper.py               ← new
    hello_world.wav                ← new
```

### `requirements.txt` (in the repo root)

This file lists the Python packages the project needs.

```text
faster-whisper==1.2.1
av==15.1.0 # faster-whisper 1.2.1 currently breaks with av>=16 so use an older version
```

### `check_whisper.py` (in `phase_0_command_line_search/`)

```python
"""Check that Whisper is installed and works on this laptop, by transcribing hello_world.wav."""

import os
import platform
import sys

import ctranslate2  # the engine faster-whisper runs on; installed with it
from faster_whisper import WhisperModel

MODEL = "large-v3-turbo"
AUDIO = os.path.join(os.path.dirname(os.path.abspath(__file__)), "hello_world.wav")  # next to this file


def main():
    """Transcribe hello_world.wav on the best device that works on this laptop."""
    if not os.path.exists(AUDIO):
        sys.exit(f"Can't find {AUDIO}\nPut hello_world.wav in the same folder as this script.")

    for device, compute_type in whisper_devices():
        try:
            print("Whisper heard:", transcribe(device, compute_type))
            return
        except Exception as error:
            print(f"Whisper didn't work on {device} ({error}).")
    sys.exit("Whisper didn't work on any device.")


def whisper_devices():
    """Return the (device, compute_type) pairs to try, best first.

    An NVIDIA GPU (cuda) is fastest, but it also needs the CUDA 12 libraries installed. The count
    below only sees the GPU, so if those libraries are missing, cuda fails and main() moves on.
    Apple silicon Macs have a built-in GPU (mps). GPUs are fast with 16-bit floats.
    The CPU works everywhere and is fast with 8-bit integers, so it is always the last choice.
    """
    devices = []
    if ctranslate2.get_cuda_device_count() > 0:
        devices.append(("cuda", "float16"))
    if platform.system() == "Darwin" and platform.machine() == "arm64":
        # The Apple silicon GPU is experimentally supported, but device="auto" never picks it, so ask for mps by name
        devices.append(("mps", "float16"))
    devices.append(("cpu", "int8"))
    print("My devices:", devices)
    return devices


def transcribe(device, compute_type):
    """Load Whisper on device and return the text it hears in hello_world.wav."""
    print(f"Loading Whisper {MODEL} on {device} ({compute_type}) ...")
    model = WhisperModel(MODEL, device=device, compute_type=compute_type)
    segments, _ = model.transcribe(
        AUDIO,
        language="en",                     # every show is English; skips language detection
        vad_filter=True,                   # skip silence and music: faster, fewer invented lines
        condition_on_previous_text=False,  # stops one mistake from repeating for minutes
    )
    return " ".join(s.text.strip() for s in segments)  # Whisper does its work here, inside main()'s try


if __name__ == "__main__":
    main()
```

### `hello_world.wav` (in `phase_0_command_line_search/`)

Download [**hello_world.wav**](https://github.com/CSSE417-AI-Apps/documents/raw/main/Guides/files/hello_world.wav) and save it in `phase_0_command_line_search/`, next to `check_whisper.py`. **Don't play it.** Whisper will tell you what it says.

Your browser may suggest a longer name like `Guides_files_hello_world`. Change it to just `hello_world` (it's still a `.wav`):

<img src="images/save_as_hello_world_wav.png" width="600" alt="Save As dialog suggesting Guides_files_hello_world, with the Guides_files_ part highlighted to delete">

In VS Code, the folder should now look like this:

<img src="images/vscode_phase_0_with_hello_world_wav.png" width="230" alt="VS Code Explorer showing phase_0_command_line_search with check_whisper.py and hello_world.wav, and requirements.txt in the repo root">

Last, check that `.gitignore` has a `.venv/` line. Add it if it's missing.

## 3. Run it: it fails

Open `check_whisper.py` and click **Run** (▶, top right of the editor). It fails, because Whisper isn't installed yet. (`ctranslate2` is the engine Whisper runs on. It installs with Whisper.)

```text
ModuleNotFoundError: No module named 'ctranslate2'
```

## 4. Make a `.venv`

A `.venv` is a folder that holds this project's own Python packages. Everyone makes their own, and it's never committed.

1. With `check_whisper.py` open, click the **Python version** in the status bar, at the bottom right. (`{ } Python`, just to its left, is the file's language. Ignore it.)

   <img src="images/vscode_status_bar_python.png" width="648" alt="VS Code status bar showing Python 3.14.7 (homebrew)">

2. Click **Create Virtual Environment...**

   <img src="images/vscode_create_virtual_environment.png" width="612" alt="Select a Python Environment menu with Create Virtual Environment...">

3. Click **Quick Create**. It also installs everything in `requirements.txt`.

   <img src="images/vscode_quick_create.png" width="603" alt="Quick Create: create a virtual environment in workspace root, installs workspace dependencies">

   **Intel Mac?** Whisper doesn't support Python 3.14 there yet. Pick **venv** (below Quick Create) instead, then Python 3.13 or 3.12.

4. Wait a minute or two while it installs. When it's done, the status bar shows `.venv`:

   <img src="images/vscode_status_bar_venv.png" width="575" alt="VS Code status bar now showing .venv (3.14.7)">

5. Close the terminal (🗑 trash can icon), then press **Ctrl+J** (**Cmd+J** on a Mac) to open a new one. Its prompt now starts with `(.venv)`. From now on, VS Code uses `.venv` for this repo, in new terminals and for the **Run** button.

## 5. Run it again: it works

Click **Run** (▶) again. The first run downloads the model (1.6 GB), so it takes a few minutes. After that it takes seconds.

```text
(.venv) you@laptop your-repo % .../.venv/bin/python .../phase_0_command_line_search/check_whisper.py
My devices: [('mps', 'float16'), ('cpu', 'int8')]
Loading Whisper large-v3-turbo on mps (float16) ...
[...] [ctranslate2] [...] [warning] The Apple Metal (MPS) backend is experimental.
Whisper heard: ...
```

On Windows and Intel Macs it says `cpu (int8)`, with no warning, or `cuda (float16)` if you set up an [NVIDIA GPU](#optional-use-an-nvidia-gpu). Now you know what `hello_world.wav` says.

## 6. Commit, then one PR

1. **Everyone:** in GitHub Desktop, commit the new files on your branch: `Add Whisper setup check`. If anything inside `.venv/` is listed, fix `.gitignore` first.
2. **One teammate:** publish the branch and open a PR ([PR workflow](GitHub_PR_Workflow.md#3-push-and-open-a-pr)). The others review it.
3. **Everyone else, after it merges:** switch to `main`, **Fetch origin**, **Pull origin**, then delete your branch (**Branch → Delete**). Your `.venv` stays.

## Optional: use an NVIDIA GPU

Whisper runs much faster on an NVIDIA GPU. That helps later, when you transcribe whole podcast episodes.

1. Run `nvidia-smi` in a terminal. If it says *not recognized*, you don't have an NVIDIA GPU. Stay on the CPU.
2. If it shows a table, install NVIDIA's **cuBLAS for CUDA 12** and **cuDNN 9 for CUDA 12**. They must be CUDA **12**, not 13. See [faster-whisper's GPU notes](https://github.com/SYSTRAN/faster-whisper#gpu) for ways to install them.
3. Run `check_whisper.py` again. It should say `cuda (float16)`. If a library is missing, it prints `Whisper didn't work on cuda (...)` and uses the CPU instead.

---

## Next →

[Course calendar](../README.md): back to the main page
