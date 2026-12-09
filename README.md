#campus-radar
Campus Radar helps college students never miss opportunities. After logging in and choosing interests, students see a notice board, a personalised feed, and notifications explaining how each event strengthens their resume. They earn points for attending lectures, hackathons and competitions, climbing a peer leaderboard. Events can also import from WhatsApp chats.
"""
Campus Radar - simple Python backend (Flask)

Run it:
    pip install flask
    python app.py
Then open http://127.0.0.1:5000

IMPORTANT ABOUT WHATSAPP
WhatsApp does NOT let websites read someone's personal group chats directly.
Scraping WhatsApp Web is against their rules and unsafe.
The safe, official-friendly way is: the student opens the group,
taps  "Export chat"  (Without media), and uploads that .txt file here,
after ticking a consent box. That is exactly what this code does.
"""

import re
from flask import Flask, jsonify, request

app = Flask(__name__)

# ---------------------------------------------------------------
# 1. A tiny "database": just a Python list kept in memory.
#    (When the server restarts it resets. Swap for SQLite later.)
# ---------------------------------------------------------------
EVENTS = [
    {"title": "HackNorth 2026 - AI for Sustainability", "category": "AI / ML",
     "date": "2026-10-14", "deadline": "2026-10-05",
     "eligibility": "All engineering undergrads", "source": "Campus"},
]

# Words that make a chat message look like an event announcement
EVENT_WORDS = ["hackathon", "workshop", "lecture", "seminar", "webinar",
               "competition", "contest", "internship", "register", "deadline"]

# Words -> interest category (used for the personalised feed)
CATEGORY_WORDS = {
    "AI / ML": ["ai", "ml", "machine learning", "deep learning"],
    "Web Development": ["web", "react", "frontend", "backend"],
    "Cybersecurity": ["ctf", "security", "cyber"],
    "Cloud Computing": ["cloud", "aws", "azure", "kubernetes"],
    "Data Science": ["data science", "analytics", "dataset"],
}


# ---------------------------------------------------------------
# 2. Helper: guess the category from the message text
# ---------------------------------------------------------------
def guess_category(text):
    text = text.lower()
    for category, words in CATEGORY_WORDS.items():
        if any(re.search(r"\b" + re.escape(w) + r"\b", text) for w in words):
            return category
    return "Open Source"  # default bucket


# ---------------------------------------------------------------
# 3. Helper: find dates like "14 Oct 2026", "14/10/2026" or "2026-10-14"
# ---------------------------------------------------------------
DATE_PATTERN = r"(\d{1,2}[/-]\d{1,2}[/-]\d{2,4}|\d{1,2}(?:st|nd|rd|th)?\s+[A-Za-z]{3,9}\s+\d{4}|\d{4}-\d{2}-\d{2})"


def find_dates(text):
    return re.findall(DATE_PATTERN, text)


# ---------------------------------------------------------------
# 4. The heart of the WhatsApp feature: read an exported chat
#    WhatsApp export lines look like:
#    12/09/2026, 10:30 - Rahul: Hackathon on 14 Oct 2026, register by 5 Oct
#    We keep ONLY the message text. We throw away names and numbers
#    so no personal data is stored.
# ---------------------------------------------------------------
LINE_PATTERN = re.compile(r"^\[?\d{1,2}/\d{1,2}/\d{2,4},?\s[^-\]]*[-\]]\s[^:]+:\s(.*)$")


def extract_events(chat_text):
    found = []
    for line in chat_text.splitlines():
        match = LINE_PATTERN.match(line.strip())
        if not match:
            continue
        message = match.group(1)                     # message only, no sender
        lowered = message.lower()
        if not any(word in lowered for word in EVENT_WORDS):
            continue                                 # not an event message
        dates = find_dates(message)
        if not dates:
            continue                                 # no date -> skip (less noise)
        found.append({
            "title": message[:80],
            "category": guess_category(message),
            "date": dates[0],
            "deadline": dates[1] if len(dates) > 1 else "TBA",
            "eligibility": "See the group message",
            "source": "WhatsApp (imported)",
        })
    return found


# ---------------------------------------------------------------
# 5. API routes the website talks to
# ---------------------------------------------------------------
@app.get("/api/events")
def list_events():
    return jsonify(EVENTS)


@app.post("/api/events")
def add_event():
    # Used by the "Post / Admin" dashboard
    data = request.get_json(force=True)
    EVENTS.insert(0, {
        "title": data.get("title", "Untitled"),
        "category": data.get("category", "Open Source"),
        "date": data.get("date", "TBA"),
        "deadline": data.get("deadline", "TBA"),
        "eligibility": data.get("eligibility", "Open to all"),
        "source": "Manual",
    })
    return jsonify({"ok": True})


@app.post("/api/whatsapp/import")
def whatsapp_import():
    # SECURITY STEP 1: the student must explicitly agree. We check on the
    # server too, because the browser checkbox alone can be bypassed.
    if request.form.get("consent") != "yes":
        return jsonify({"error": "Permission not given"}), 403

    # SECURITY STEP 2: only accept a small .txt file (the WhatsApp export)
    file = request.files.get("chat")
    if not file or not file.filename.lower().endswith(".txt"):
        return jsonify({"error": "Please upload the exported .txt chat"}), 400
    raw = file.read(2_000_000)                      # read at most 2 MB

    # SECURITY STEP 3: process in memory only. The raw chat is never saved
    # to disk; only the extracted event details are kept.
    chat_text = raw.decode("utf-8", errors="ignore")
    new_events = extract_events(chat_text)
    EVENTS[0:0] = new_events                        # add to the front of the list
    return jsonify({"imported": len(new_events), "events": new_events})


# ---------------------------------------------------------------
# 6. Serve the website itself (put campus-radar.html next to this file)
# ---------------------------------------------------------------
@app.get("/")
def home():
    return app.send_static_file("campus-radar.html")


if __name__ == "__main__":
    app.static_folder = "."                         # look for the html in this folder
    app.run(debug=True)
