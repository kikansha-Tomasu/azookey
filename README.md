# AzooKey Live Bridge

**[日本語はこちら (Japanese)](README.ja.md)**

A Windows desktop bridge that uses [azooKey for Windows](https://github.com/fkunn1326/azooKey-Windows) (`azookey-server.dll`) for inline live conversion. IME registration and administrator privileges are not required.

---

## Requirements and setup

- **OS:** Windows 10 / 11 (64-bit)
- **Python:** 64-bit Python 3.10 or later (standard library and `tkinter` only; no additional packages)
  - `azookey-server.dll` is x64-only, so 32-bit Python is not supported.
- **AzooKey runtime placement** (the binary files are not included in this repository):
  1. Obtain `azookey-server.dll`, `Dictionary/`, `llama_cpu/`, and optionally `llama_vulkan/`, `llama_cuda/`, or `zenz.gguf` from a release of [azooKey for Windows](https://github.com/fkunn1326/azooKey-Windows).
  2. Place them under `azookey-runtime/app/` in the repository root, or select an existing AzooKey installation folder from the settings screen after the app starts.

### Starting the application

```bat
run.bat
```

When `.venv` exists, it is used first. Otherwise, `app.py` is launched with `pythonw` or `python` from the system `PATH` (`python app.py` also works).

---

## Features and settings

- **Phrase-level confirmation:** Selecting a candidate confirms only that phrase and continues conversion for the following phrases.
- **Zenzai and context:** Uses `zenz.gguf` (Zenzai v3) and up to 60 characters of left context. Zenzai can be enabled or disabled and the profile or inference backend (`CPU`, `Vulkan`, or `CUDA`) can be changed from the settings screen. Context resets for shortcuts other than arrow keys, `Home`, `End`, `PageUp`, `PageDown`, `Delete`, `Tab`, `Escape`, mouse clicks, and `Ctrl+C` while not converting.
- **Conversion learning:** Learning is saved only when the second or later candidate is explicitly selected and confirmed. A maximum of 2,000 entries is retained, readings are limited to 24 characters, and incomplete consonants are excluded. The learning-history window supports search, copy, individual deletion, and a full reset.
- **Alphanumeric and capitalization control:** `CapsLock` is ignored in Japanese mode. English mode supports direct Unicode output or normal input passthrough through the "pass English mode through" setting.
- **Input and display settings:** Toggle full-width/half-width spaces, temporary half-width alphanumeric input with `Shift + letter`, display size (standard / large / extra large), OS theme/DPI/text scaling, tray minimization, and start minimized.

---

## Key bindings and operations

### Mode switching

| Key or action | Behavior |
| :--- | :--- |
| `Scroll Lock` / `half-width/full-width` / `Alt + ~` / `Ctrl + Space` / `Muhenkan` | Toggle Japanese (`ON`) / English (`OFF`) and confirm any pending text |
| `Henkan` / `Katakana-Hiragana` / `IME ON` | Switch to Japanese (`ON`) (`Henkan` selects the next candidate while converting) |
| `Eisu` / `IME OFF` | Switch to English (`OFF`) |
| "Live conversion" button on screen (drag / right double-click) | Move its position (saved automatically) / reset its position |

### While converting Japanese text

| Key or action | Behavior |
| :--- | :--- |
| Symbols / numeric keypad | Convert to full-width symbols (`/` -> `・`, `-` -> `ー`, `[ ]` -> `「」`, and others). `、。！？` confirm automatically; numeric-keypad keys `0`-`9`, `.`, `/`, `-`, `+`, and `*` remain half-width |
| `Shift + letter` (when enabled) | Temporarily enter half-width alphanumeric text (`.`, `,`, `!`, `?`, and others remain supported). Returns to kana after confirmation or candidate selection followed by additional input |
| `Space` / `Shift + Space` / `Henkan` | Select candidates (`Shift+Space` reverses the order). Additional input while selecting confirms the text; numeric-keypad keys `1`-`6` also confirm a selected candidate |
| `PageDown` / `PageUp` | Move candidate pages in increments of six |
| `Shift + Left` / `Shift + Right` | Shrink or expand the phrase boundary |
| `F6` / `F7` / `F8` / `F9` / `F10` | Convert to hiragana / full-width katakana / half-width katakana / full-width alphanumeric / half-width alphanumeric while retaining uppercase and symbols such as `-` |
| `Left` / `Right` / `Home` / `End` | Return to the reading view and move the cursor for in-place editing (returning to the end restarts live conversion) |
| `Backspace` | Delete one Roman-letter character while entering consonants; otherwise delete one kana character |
| `Escape` | Cancel candidate selection, or erase pending text if no candidate is selected |
| `Tab` / `Ctrl`, `Alt`, or `Win` shortcuts | Confirm and pass the key through |
| Click in document / focus change | Confirm and detach immediately |

### Learning-history window

- `Ctrl+C`, `Enter`, or double-clicking a cell copies in `reading<Tab>candidate` format.
- `Ctrl+F` searches; `Ctrl+A` selects all; `Delete` deletes; `F5` reloads; `Escape` clears the search or closes the window.

---

## File layout and storage

```text
.
├── .github/workflows/ci.yml # Windows automated-test CI
├── .gitignore
├── app.py                   # GUI and conversion control
├── azookey_client.py        # azookey-server.dll integration and GPU backend diagnostics
├── LICENSE                  # MIT License
├── README.md                # English documentation
├── README.ja.md             # Japanese documentation
├── requirements.txt         # Uses the standard library only
├── run.bat                  # Launch script (.venv preferred)
├── tests/                   # unittest unit tests
└── windows_input.py         # Windows hooks (WH_KEYBOARD_LL / WH_MOUSE_LL), input dispatch, and notification-area icon
```

Runtime layout for local execution (`.gitignore` entries):

```text
azookey-runtime/app/
├── Dictionary/              # Conversion dictionary (required)
├── EmojiDictionary/         # Emoji dictionary (optional)
├── llama_cpu/               # Zenzai CPU backend (required)
├── llama_vulkan/            # Zenzai Vulkan backend (optional)
├── llama_cuda/              # Zenzai CUDA backend (optional)
├── azookey-server.dll       # Conversion engine DLL (required)
└── zenz.gguf                # Zenzai v3 model (optional)
```

- **Settings and data location** (if `%APPDATA%` is not writable, the `.appdata\` fallback is used. JSON is saved atomically through a temporary file and corrupt files are moved to `.corrupt.<timestamp>`):
  - `%APPDATA%\AzooKeyLiveBridge\settings.json`: application settings
  - `%APPDATA%\AzooKeyLiveBridge\learning.json`: conversion-learning history
  - `%APPDATA%\Azookey\settings.json`: AzooKey engine settings

---

## Tests

Run with the standard-library `unittest` module:

```powershell
python -m unittest discover -s tests -v
```

---

## Notes and limitations

- **Password fields:** Japanese mode hooks input, so switch to English mode or exit the application.
- **Administrator-privileged apps (UIPI):** When an administrator-privileged app is in the foreground, hooks and input dispatch with normal user privileges are disabled.
- **No reconversion:** Already confirmed or existing text cannot be reconverted or resegmented.
- **Zenzai GPU backends (Vulkan / CUDA)** (falls back to `CPU` when unavailable):
  - `Vulkan (GPU)`: No additional SDK required; uses `ggml-vulkan.dll` and `vulkan-1.dll`.
  - `CUDA (NVIDIA)`: CUDA 12 runtime DLLs are required (`cudart64_12.dll`, `cublas64_12.dll`, and `cublasLt64_12.dll`). They are detected automatically from `CUDA_PATH`, `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.*\bin`, `nvidia-cuda-runtime-cu12` / `nvidia-cublas-cu12` in `.venv`, the `llama_cuda` folder, and related locations.
