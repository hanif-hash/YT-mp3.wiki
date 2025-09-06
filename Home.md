Welcome to the YT-mp3 wiki!
"""
Legal Video→MP3 Converter

What it does (allowed):
- Lets users upload their OWN videos or audio files (or files they have rights to use) and converts them to MP3.
- Does NOT download from YouTube or any other site.

How to run locally:
1) Install Python 3.10+
2) Install FFmpeg (required):
   - Windows: https://www.gyan.dev/ffmpeg/builds/ (add ffmpeg/bin to PATH)
   - macOS (Homebrew): brew install ffmpeg
   - Linux (Debian/Ubuntu): sudo apt-get install ffmpeg
3) Create a virtual env (optional but recommended)
4) pip install -r requirements.txt
5) python app.py
6) Open http://127.0.0.1:5000

Files in this single script:
- This file acts as the Flask app and also writes a minimal HTML template at runtime on first run.

Note: Only upload content you have the right to convert.
"""

import os
import pathlib
import secrets
import subprocess
from flask import Flask, request, send_from_directory, render_template_string, redirect, url_for, flash
from werkzeug.utils import secure_filename

# ---------- Config ----------
UPLOAD_DIR = pathlib.Path("uploads")
OUTPUT_DIR = pathlib.Path("outputs")
ALLOWED_EXTS = {"mp4", "mov", "mkv", "avi", "webm", "m4a", "wav", "flac", "aac", "ogg"}
MAX_CONTENT_LENGTH = 1024 * 1024 * 1024  # 1 GB

app = Flask(__name__)
app.config["SECRET_KEY"] = secrets.token_hex(16)
app.config["MAX_CONTENT_LENGTH"] = MAX_CONTENT_LENGTH

UPLOAD_DIR.mkdir(exist_ok=True)
OUTPUT_DIR.mkdir(exist_ok=True)

# ---------- Helpers ----------

def allowed_file(filename: str) -> bool:
    return "." in filename and filename.rsplit(".", 1)[1].lower() in ALLOWED_EXTS


def convert_to_mp3(input_path: pathlib.Path, output_path: pathlib.Path) -> None:
    """Run ffmpeg to extract audio to MP3 (CBR 192k, 44.1kHz)."""
    cmd = [
        "ffmpeg", "-y",  # overwrite
        "-i", str(input_path),
        "-vn",                 # no video
        "-acodec", "libmp3lame",
        "-b:a", "192k",
        "-ar", "44100",
        str(output_path),
    ]
    subprocess.run(cmd, check=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE)


# ---------- Routes ----------

INDEX_HTML = r"""
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Legal Video→MP3 Converter</title>
    <style>
      body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,sans-serif;max-width:840px;margin:3rem auto;padding:0 1rem}
      .card{border:1px solid #e5e7eb;border-radius:16px;padding:24px;box-shadow:0 4px 20px rgba(0,0,0,0.04)}
      .btn{appearance:none;border:0;border-radius:9999px;padding:12px 20px;background:#111;color:#fff;font-weight:600;cursor:pointer}
      .btn:disabled{opacity:.6;cursor:not-allowed}
      .muted{color:#6b7280}
      .grid{display:grid;gap:16px}
      .grid-2{grid-template-columns:1fr 1fr}
      footer{margin-top:32px;color:#6b7280}
      .flash{background:#f0fdf4;border:1px solid #86efac;color:#14532d;padding:10px 14px;border-radius:10px;margin-bottom:12px}
      .error{background:#fef2f2;border:1px solid #fecaca;color:#7f1d1d}
      input[type=file]{padding:10px;border:1px dashed #cbd5e1;border-radius:12px;width:100%}
      progress{width:100%;height:14px}
    </style>
  </head>
  <body>
    <h1>Legal Video→MP3 Converter</h1>
    <p class="muted">Upload your own file (or a file you are licensed to use) and get an MP3. No third‑party site downloads.</p>

    {% with messages = get_flashed_messages(with_categories=true) %}
      {% if messages %}
        {% for category, message in messages %}
          <div class="flash {{ 'error' if category == 'error' else '' }}">{{ message }}</div>
        {% endfor %}
      {% endif %}
    {% endwith %}

    <div class="card">
      <form id="form" action="{{ url_for('upload') }}" method="post" enctype="multipart/form-data">
        <div class="grid">
          <input id="file" type="file" name="file" accept="video/*,audio/*" required>
          <button id="btn" class="btn" type="submit">Convert to MP3</button>
        </div>
        <p class="muted">Allowed: mp4, mov, mkv, avi, webm, m4a, wav, flac, aac, ogg. Max 1GB.</p>
        <progress id="prog" value="0" max="100" hidden></progress>
      </form>
    </div>

    {% if filename %}
    <div class="card" style="margin-top:16px">
      <p>Done! Download your MP3:</p>
      <p><a class="btn" href="{{ url_for('download', name=filename) }}">Download MP3</a></p>
    </div>
    {% endif %}

    <footer>
      <small>Only upload content you have the right to convert. This tool does not fetch content from other websites.</small>
    </footer>

    <script>
      const form = document.getElementById('form');
      const prog = document.getElementById('prog');
      const btn = document.getElementById('btn');
      form.addEventListener('submit', (e) => {
        e.preventDefault();
        const data = new FormData(form);
        const xhr = new XMLHttpRequest();
        xhr.open('POST', form.action, true);
        xhr.upload.onprogress = (evt) => {
          if (evt.lengthComputable) {
            const percent = Math.round((evt.loaded / evt.total) * 100);
            prog.hidden = false; prog.value = percent;
            btn.disabled = true; btn.textContent = `Uploading… ${percent}%`;
          }
        };
        xhr.onload = () => {
          if (xhr.status === 200) {
            window.location.href = xhr.responseURL;
          } else {
            alert('Upload failed.');
            btn.disabled = false; btn.textContent = 'Convert to MP3';
          }
        };
        xhr.send(data);
      });
    </script>
  </body>
</html>
"""


@app.route("/", methods=["GET"])
def index():
    return render_template_string(INDEX_HTML, filename=None)


@app.route("/upload", methods=["POST"])
def upload():
    f = request.files.get("file")
    if not f or f.filename == "":
        flash("No file provided.", "error")
        return redirect(url_for("index"))

    if not allowed_file(f.filename):
        flash("Unsupported file type.", "error")
        return redirect(url_for("index"))

    safe_name = secure_filename(f.filename)
    stem = pathlib.Path(safe_name).stem
    ext = pathlib.Path(safe_name).suffix

    # Save upload
    input_path = UPLOAD_DIR / f"{stem}-{secrets.token_hex(6)}{ext}"
    f.save(input_path)

    # Convert
    mp3_name = f"{stem}.mp3"
    output_path = OUTPUT_DIR / mp3_name
    try:
        convert_to_mp3(input_path, output_path)
    except subprocess.CalledProcessError as e:
        flash("Conversion failed. Ensure FFmpeg is installed.", "error")
        return redirect(url_for("index"))

    # Show download link
    return render_template_string(INDEX_HTML, filename=mp3_name)


@app.route("/download/<path:name>")
def download(name):
    return send_from_directory(OUTPUT_DIR, name, as_attachment=True)


if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(host="0.0.0.0", port=port, debug=True)