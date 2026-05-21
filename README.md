Starlink Data Usage Scraper
An interactive python script that extracts daily data usage (GB) from saved Starlink account HTML pages and exports them into a structured CSV file.

Quick Start Guide
After cloning the GitHub repository, open your terminal and run the following commands to set up your environment:

PowerShell
# 1. Create a virtual environment
python -m venv .venv

# 2. Activate the virtual environment
.venv\Scripts\Activate.ps1

# 3. Install required libraries
pip install -r requirements.txt
Configuration
Before running the scraper, you must specify which HTML file to process by updating the default path in the script.

Open scraper.py in your code editor.

Locate Line 242 (or near the bottom of the file).

Manually change the filename string to match your saved HTML file:

Python
# ── Default file paths ───────────────────────────────────────────────────────
DEFAULT_HTML = "Feb-Mar.html"           # <-- Change this to your target filename
DEFAULT_CSV  = "starlink_data_usage.csv" # Output CSV file