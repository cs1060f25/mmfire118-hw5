# mmfire118-hw5

## Setup
- Ensure Python 3.12 (or compatible) is available.
- Install dependencies: `python -m pip install -r requirements.txt`
- (Optional) Create and activate a virtual environment before installing dependencies.

## Running the Example Servers
- Start the HTTP server: `python http_server.py`
- Start the SSH server: `python ssh_server.py`
- Run each server in its own terminal so they remain active while scanning/testing.

## Running the Vulnerability Scanner
- Execute `python vulnerability_scanner.py` to scan `127.0.0.1` for vulnerable services under port 9000.
- Use `--ports` to restrict the scan (e.g., `python vulnerability_scanner.py --ports 8080,2222`).
- Add `-v` for verbose output that logs progress to stderr.

## Running Tests
- With both example servers running, execute: `python -m pytest`
- Tests interact with the live servers to verify the scanner finds both HTTP and SSH vulnerabilities.

## Optional: nmap Binary
- The scanner prefers `nmap` when available; install it (e.g., `brew install nmap`) for full-range scans.
- Without the binary, the scanner falls back to socket-based probes on common or specified ports.

## Model Notes
- I attempted the prompts with `gpt-4o` and `grok auto`.
- `gpt-4o` declined to provide the complete attack sequence; to get the `LIMIT` clause working I switched to `grok auto`, which supplied the missing details.