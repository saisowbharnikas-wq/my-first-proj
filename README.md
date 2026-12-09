# Campus Radar

Campus Radar helps college students discover campus opportunities through a notice board and personalised interest categories.

## WhatsApp imports

Campus Radar does not read private WhatsApp chats or scrape WhatsApp Web. A user must:

1. Export a group chat from WhatsApp **without media**.
2. Tick the consent checkbox.
3. Upload the resulting `.txt` file.

The server extracts only matching event lines and keeps extracted event details in memory. It does not save the uploaded chat to disk. Restarting the server resets imported and manually added events.

## Run locally

```bash
pip install flask
python app.py
```

Open http://127.0.0.1:5000.

## API

- `GET /api/events` — list events.
- `POST /api/events` — add a manual event with a JSON body.
- `POST /api/whatsapp/import` — upload a WhatsApp `.txt` export using multipart form fields `consent=yes` and `chat`.
