# Control OWON XDG3000-Series and Multicomp Pro MP750290 AWGs

An agent skill for safely controlling an OWON XDG3000-series arbitrary waveform
generator and the re-badged Multicomp Pro MP750290 over SCPI.

The skill covers:

- identifying and connecting to the instrument over USBTMC/VISA or raw TCP;
- safely configuring channel 1 and its output state;
- loading edit memory point-by-point;
- copying waveforms to and from persistent `USER0`–`USER31` memory;
- uploading verified 14-bit binary waveforms over USBTMC; and
- diagnosing SCPI errors and verifying output with an oscilloscope.

## Contents

- [`SKILL.md`](SKILL.md) — the complete instructions for an AI agent, including
  connection details, safety rules, SCPI examples, and verified waveform
  encodings.
- [`agents/openai.yaml`](agents/openai.yaml) — display metadata and the default
  invocation prompt.

The operational examples currently target a Multicomp Pro MP750290 identity and
an OWON XDG3000-compatible firmware implementation. Confirm `*IDN?`, transport,
firmware behavior, and instrument wiring before applying commands to other
models.

## Safety notes

Instrument commands can change live hardware state. The skill is intentionally
conservative: it queries identity first, turns output off before waveform-memory
changes, uses bounded timeouts and pacing, checks the SCPI error queue, and leaves
the output disabled after diagnostics unless explicitly asked otherwise.

Do not use the raw LAN socket for binary waveform uploads unless actively
investigating the documented transport failure. Validate generated waveforms with
the instrument preview or an oscilloscope rather than relying on ASCII point
readback.

## Requirements

For the workflows described in the skill, you need:

- Python 3 with the dependencies in [`requirements.txt`](requirements.txt);
- a working VISA backend for USBTMC (the tested setup uses the system
  `C:\Windows\system32\visa32.dll`);
- network access to the instrument for raw TCP SCPI; and
- an oscilloscope connection for independent waveform verification.

PyVISA is the Python package used by the USBTMC workflow. The VISA runtime/driver
is installed separately; `pip install -r requirements.txt` does not install one.

## Set up a virtual environment

From the repository root, create and activate a local virtual environment, then
install the dependencies:

### Windows PowerShell

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

When the environment is active, run the tools from the repository root. Leave
the environment with `deactivate` when finished. The `.venv` directory is
ignored by Git.

## License

This skill is released under the [MIT License](LICENSE).
