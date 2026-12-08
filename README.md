# EX01 Developing a Simple Webserver
## Date:08/12/2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from html import escape
import json
import platform
import subprocess
import os

HOST = "127.0.0.1"
PORT = 8000
WEB_ROOT = Path(__file__).resolve().parent
TEMPLATE = WEB_ROOT / "index.html"

POWERSHELL_QUERY = r"""
$os = Get-CimInstance Win32_OperatingSystem
$system = Get-CimInstance Win32_ComputerSystem
$cpu = Get-CimInstance Win32_Processor | Select-Object -First 1
$gpu = Get-CimInstance Win32_VideoController | Select-Object -First 1
$driveName = [Environment]::GetEnvironmentVariable('SystemDrive')
$drive = Get-CimInstance Win32_LogicalDisk |
    Where-Object { $_.DeviceID -eq $driveName } |
    Select-Object -First 1

[ordered]@{
  os = $os.Caption
  version = $os.Version
  build = $os.BuildNumber
  architecture = $os.OSArchitecture
  manufacturer = $system.Manufacturer
  model = $system.Model
  cpu = $cpu.Name
  cores = $cpu.NumberOfCores
  logical_processors = $cpu.NumberOfLogicalProcessors
  ram_gb = [math]::Round($system.TotalPhysicalMemory / 1GB, 1)
  graphics = $gpu.Name
  drive = $driveName
  disk_size_gb = [math]::Round($drive.Size / 1GB, 0)
  disk_free_gb = [math]::Round($drive.FreeSpace / 1GB, 0)
} | ConvertTo-Json -Compress
"""


def get_specs():
    """Read Windows and hardware details from this computer."""
    try:
        result = subprocess.run(
            [
                "powershell.exe",
                "-NoProfile",
                "-NonInteractive",
                "-Command",
                POWERSHELL_QUERY,
            ],
            capture_output=True,
            text=True,
            timeout=12,
            check=True,
        )
        data = json.loads(result.stdout.strip())
    except (
        OSError,
        subprocess.SubprocessError,
        json.JSONDecodeError,
    ):
        cpu_count = os.cpu_count() or "Unavailable"
        data = {
            "os": f"{platform.system()} {platform.release()}",
            "version": platform.version(),
            "build": "Unavailable",
            "architecture": platform.machine(),
            "manufacturer": "Unavailable",
            "model": "Unavailable",
            "cpu": platform.processor() or "Unavailable",
            "cores": cpu_count,
            "logical_processors": cpu_count,
            "ram_gb": "Unavailable",
            "graphics": "Unavailable",
            "drive": "Unavailable",
            "disk_size_gb": "Unavailable",
            "disk_free_gb": "Unavailable",
        }

    data["python"] = platform.python_version()
    return data


def safe(value):
    if value is None or value == "":
        value = "Unavailable"
    return escape(str(value))


def render_page():
    data = get_specs()
    values = {
        key: safe(data.get(key))
        for key in (
            "os",
            "version",
            "build",
            "architecture",
            "manufacturer",
            "model",
            "cpu",
            "cores",
            "logical_processors",
            "ram_gb",
            "graphics",
            "drive",
            "disk_size_gb",
            "disk_free_gb",
            "python",
        )
    }

    page = TEMPLATE.read_text(encoding="utf-8")
    for key, value in values.items():
        page = page.replace("{{" + key + "}}", value)
    return page.encode("utf-8")


class SpecsHandler(SimpleHTTPRequestHandler):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, directory=str(WEB_ROOT), **kwargs)

    def do_GET(self):
        if self.path in ("/", "/index.html"):
            body = render_page()
            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
            return

        super().do_GET()

    def log_message(self, format, *args):
        message = format % args
        print(
            f"[{self.log_date_time_string()}] "
            f"{self.address_string()} - {message}"
        )


if __name__ == "__main__":
    server = ThreadingHTTPServer((HOST, PORT), SpecsHandler)
    print(f"Serving at http://{HOST}:{PORT}/ (press Ctrl+C to stop)")

    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\nStopping webserver...")
    finally:
        server.server_close()


## OUTPUT:
<img width="1902" height="1020" alt="Screenshot 2026-12-08 160239" src="https://github.com/user-attachments/assets/3c901518-225c-47d2-8459-5ea478b3cb76" />



## RESULT:
The program for implementing simple webserver is executed successfully.
