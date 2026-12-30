# X-Nana Unzip

<p align="center">
  <a href="https://xnanaofficial-afk.github.io/">Official Website</a> ·
  <a href="https://wa.me/8801720041639">WhatsApp Support</a>
</p>

A cross-platform Python command-line utility for recovering the password of ZIP archives you own or are explicitly authorized to access. It tests candidate passwords from its bundled wordlist and extracts the archive when a matching password is found.

> **Authorized use only:** Use this tool only with archives you own or have explicit permission to recover. Do not use it to access someone else's files or bypass access controls without authorization. You are responsible for complying with applicable law.

## Requirements

- Python 3.8 or newer
- Windows, macOS, or Linux
- Optional: `pyzipper` for WinZip AES-encrypted archives

## Install

1. Install Python from https://www.python.org/downloads/ (Windows users: enable **Add Python to PATH**).
2. Download this repository using **Code → Download ZIP**, then extract it.
3. Open PowerShell, Command Prompt, or Terminal in the extracted project folder.
4. Install:

```bash
python -m pip install .
```

Optional AES support:

```bash
python -m pip install ".[aes]"
```

## Run

Recover and extract an archive you are authorized to access:

```bash
x-nana-unzip -z "my-archive.zip" -o "extracted"
```

If the command is not found:

```bash
python -m x_nana_unzip -z "my-archive.zip" -o "extracted"
```

See all options:

```bash
x-nana-unzip --help
```

Windows may use `py` instead of `python`; macOS/Linux may use `python3`.

## Project contents

- `src/x_nana_unzip/` — application package
- `tests/` — self-tests and ZIP test helpers
- `scripts/` — helper scripts
- `assets/` — XNANA logo and cover artwork
- `pyproject.toml` — package and command configuration
- `requirements.txt` — dependencies

## Contact

- Website: https://xnanaofficial-afk.github.io/
- WhatsApp: https://wa.me/8801720041639

## License

See [LICENSE](LICENSE).
