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

from faster_whisper import WhisperModel

MODEL = "large-v3-turbo"
AUDIO = os.path.join(os.path.dirname(os.path.abspath(__file__)), "hello_world.wav")  # next to this file


def main():
    """Transcribe hello_world.wav on the GPU if it works with no setup, else on the CPU."""
    if not os.path.exists(AUDIO):
        sys.exit(f"Can't find {AUDIO}\nPut hello_world.wav in the same folder as this script.")

    if platform.system() == "Darwin" and platform.machine() == "arm64":  # GPU built in (mps)
        try:
            text = transcribe("mps", "float16")  # GPUs are fast with 16-bit floats
        except Exception as error:
            print(f"The GPU didn't work ({error}). Trying the CPU instead.")
            text = transcribe("cpu", "int8")
    else:
        # The CPU works everywhere. An NVIDIA GPU ("cuda") needs CUDA 12 installed first.
        text = transcribe("cpu", "int8")  # CPUs are fast with 8-bit integers
    print("Whisper heard:", text)


def transcribe(device, compute_type):
    """Load Whisper on device and return the text it hears in hello_world.wav."""
    print(f"Loading Whisper {MODEL} on {device} ({compute_type}) ...")
    model = WhisperModel(MODEL, device=device, compute_type=compute_type)
    segments, _ = model.transcribe(AUDIO, language="en")
    return " ".join(s.text.strip() for s in segments)  # Whisper does its work here, inside main()'s try


if __name__ == "__main__":
    main()
```

### `hello_world.wav` (in `phase_0_command_line_search/`)

Download [**hello_world.wav**](https://github.com/CSSE417-AI-Apps/documents/raw/main/Guides/files/hello_world.wav) and move it next to `check_whisper.py`. **Don't play it.** Whisper will tell you what it says.

Last, check that `.gitignore` has a `.venv/` line. Add it if it's missing.

## 3. Run it: it fails

Open `check_whisper.py` and click **Run** (▶, top right of the editor). It fails, because Whisper isn't installed yet:

```text
ModuleNotFoundError: No module named 'faster_whisper'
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
Loading Whisper large-v3-turbo on mps (float16) ...
[...] [ctranslate2] [...] [warning] The Apple Metal (MPS) backend is experimental.
Whisper heard: ...
```

On Windows and Intel Macs it says `cpu (int8)`, with no warning. Now you know what `hello_world.wav` says.

## 6. Commit, then one PR

1. **Everyone:** in GitHub Desktop, commit the new files on your branch: `Add Whisper setup check`. If anything inside `.venv/` is listed, fix `.gitignore` first.
2. **One teammate:** publish the branch and open a PR ([PR workflow](GitHub_PR_Workflow.md#3-push-and-open-a-pr)). The others review it.
3. **Everyone else, after it merges:** switch to `main`, **Fetch origin**, **Pull origin**, then delete your branch (**Branch → Delete**). Your `.venv` stays.

---

## Next →

[Course calendar](../README.md): back to the main page
