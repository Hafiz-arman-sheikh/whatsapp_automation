# WhatsApp Automation — Test Message Sender

A small Python script that sends a short test message to a list of contacts through **WhatsApp Web** in your own Chrome browser, using **Selenium**. Contacts are read from an Excel file (`contacts.xlsx`).

> **No API keys, tokens or `.env` file are needed.** Login happens by scanning the WhatsApp Web QR code in your own browser each time you run the script. Never commit `contacts.xlsx`, browser session folders, or personal data to this repo — they are already listed in `.gitignore`.

## How it works

1. `bot.py` reads phone numbers (column A) and names (column B) from `contacts.xlsx`.
2. It opens Chrome with Selenium and loads https://web.whatsapp.com — you scan the QR code once.
3. For each contact it opens `web.whatsapp.com/send?phone=<number>`, waits for the chat box, checks the prefilled message, presses Enter, and records the result as `completed`, `failed`, or `uncertain`.
4. It waits 15–25 seconds between contacts and prints a summary at the end.

## Requirements

- Python 3.10 or newer
- Google Chrome installed
- A WhatsApp account, and contacts who expect your messages

## Setup

```bash
# 1. Create and activate a virtual environment (recommended)
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt
```

Direct dependencies (`requirements.txt`): Selenium, webdriver-manager, pandas, openpyxl. ChromeDriver is downloaded automatically by `webdriver-manager`.

## Contacts file (`contacts.xlsx`)

Create `contacts.xlsx` in the project folder with a **header row**. Column A = phone, column B = name.

| phone | name |
| --- | --- |
| 923001234567 | Ahmed |
| 923211234567 | Sara |

Rules:

- Phone numbers must include the country code **without** `+` or `00` (for example `923001234567` for Pakistan). Spaces, brackets and dashes are removed automatically.
- Numbers are read as text, so leading zeros are preserved — but a missing country code will be skipped with an error.
- Empty rows are ignored. A row with an invalid number is skipped and counted as failed.
- `contacts.xlsx` is **not** committed to git (see `.gitignore`). Do not share it — it contains personal phone numbers.

## Run

```bash
python bot.py
```

1. Chrome opens at WhatsApp Web. Scan the QR code with your phone.
2. When the chat list is visible, press **Enter** in the terminal.
3. The script sends the test message to each contact and prints `[OK]`, `[FAILED]` or `[UNCERTAIN]` per contact.
4. At the end it prints a summary (completed / failed / skipped / uncertain). Press **Enter** again to close the browser.

The message text is fixed in `bot.py` (`send_whatsapp_message`): a short greeting in Roman Urdu saying it is a test message from the automation script. Edit that function if you need different wording.

## Project structure

```
whatsapp_automation/
├── bot.py            # The sender script (Selenium + WhatsApp Web)
├── requirements.txt  # Direct Python dependencies
├── contacts.xlsx     # Your contacts (you create this; never committed)
└── .gitignore        # Keeps venv, contacts and session data out of git
```

## ⚠️ Safety warning — read before running

- **Your number can be banned.** This script uses unofficial browser automation, not the official WhatsApp Business API. WhatsApp detects and blocks automation; bulk or repeated messaging can get your number temporarily or permanently banned. Use it only for small, occasional test messages.
- **Only message people who expect to hear from you.** Do not use this for spam, marketing blasts, or messaging strangers — that violates WhatsApp's Terms of Service and can get your account banned.
- **Keep it slow and small.** The built-in 15–25 second delay between messages is deliberate. Do not remove it or raise the volume.
- **Composer-clear is not delivery proof.** The script only confirms the send action completed; check WhatsApp ticks in the chat to confirm delivery. A result of `uncertain` means the message may have been sent — check the chat before resending to avoid duplicates.
- **WhatsApp Web changes break selectors.** If WhatsApp updates its web interface, the message-box selector in `bot.py` may stop matching and the script will report failures. That is expected and needs a selector update, not repeated retries.

## Limitations

- Requires an interactive terminal and a visible Chrome window (QR scan + Enter presses); it cannot run headless or in CI as-is.
- One WhatsApp account at a time, one message template per run.
- No scheduling, no replies handling, no media sending.

## Troubleshooting

- `File nahi mili: contacts.xlsx` — create the file in the same folder as `bot.py` (see format above).
- `Chat ka message box nahi mila` — make sure you are logged in to WhatsApp Web and the chat list is open before pressing Enter; check for an invalid-number popup.
- `Message box mila, lekin expected prefilled message nahi aaya` — WhatsApp Web may have changed; wait a few seconds and retry once, then check the chat manually.
- ChromeDriver errors — delete the cached driver so `webdriver-manager` downloads a fresh one matching your Chrome version, then rerun.
