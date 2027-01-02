import os
import re
import json
import asyncio
import subprocess
import shutil
import html
import base64
import math
import tempfile
from playwright.async_api import async_playwright
from gtts import gTTS

# ==============================================================================
# --- DUAL FORMAT CONTROLS (16:9 HORIZONTAL + 9:16 VERTICAL) ---
# ==============================================================================
# GitHub Actions / local configuration. Put backgrounds and logo in assets/.
REPO_ROOT = os.path.dirname(os.path.abspath(__file__))
BG_FOLDER = os.environ.get("BG_FOLDER", os.path.join(REPO_ROOT, "assets"))
JSON_FILE = os.environ.get("QUIZ_JSON_PATH", os.path.join(REPO_ROOT, "input", "quiz.json"))
CSV_FILE = os.environ.get("QUIZ_CSV_PATH", os.path.join(REPO_ROOT, "input", "quiz.csv"))  # Optional fallback
OUTPUT_DIR = os.environ.get("OUTPUT_DIR", os.path.join(REPO_ROOT, "output"))
LOGO_FILE = os.environ.get("LOGO_FILE", os.path.join(BG_FOLDER, "Icon.png"))

# Per-quiz background rotation across bg_1 .. bg_32 in BG_FOLDER (starting at 1)
START_QUIZ_INDEX = 1          # 1-based start (1 = Quiz #1 / bg_1)
QUIZZES_COUNT = 20             # Total number of quiz questions to process (1..32)
MAX_FOLDER_BG_INDEX = 32
BG_EXTENSIONS = (".png", ".jpg", ".jpeg", ".webp")

# Voice & Option controls
READ_OPTIONS_IN_VOICE = True   # Always speak Option A, B, C, D in TTS
IGNORE_TTS_OVERRIDE = True     # Force question + options voice even if tts_ta/tts_en exists
READ_MATCH_PAIRS_IN_VOICE = True # Speak match-the-following left/right pairs in TTS

# 5-second countdown beep controls (no 5-minute beep)
TIMER_SECONDS = 5              # Countdown seconds (5 -> 4 -> 3 -> 2 -> 1)
BEEP_FREQ = 1000               # Countdown beep pitch in Hz
BEEP_DURATION = 0.14           # Beep length in seconds per countdown step
POST_QUIZ_BEEP_SECONDS = 0     # Keep 0 (no long beep tail)
END_VIDEO_BEEP_SECONDS = 0     # Keep 0 (no 5-minute beep at end)

# Choose one or both: ["9:16", "16:9"], ["16:9"], or ["9:16"]
EXPORT_FORMATS = ["9:16"]

FORMAT_PRESETS = {
    "9:16": {"width": 1080, "height": 1920, "aspect": "9:16", "tag": "9x16"},
    "16:9": {"width": 1920, "height": 1080, "aspect": "16:9", "tag": "16x9"},
}

VERTICAL_CHUNK_SIZE = 10        # 9:16 split size
CLEANUP_TEMP_ON_ERROR = False  # Set True once your batch pipeline is verified

LANGUAGES_10 = {
    "Arabic": "ar",
    "Urdu": "ur",
    "Indonesian": "id",
    "Bengali": "bn",
    "Hindi": "hi",
    "English": "en",
    "Malayalam": "ml",
    "Tamil": "ta",
    "Kannada": "kn",
    "French": "fr",
}

VOICE_LANGUAGE = "Tamil"
VOICE_SPEED = 1.00

TAMIL_VOICE_ENGINE = "edge"
TAMIL_EDGE_VOICES = [
    "ta-IN-ValluvarNeural",
    "ta-MY-KaniNeural",
    "ta-SG-VenbaNeural",
    "ta-LK-SaranyaNeural",
]
TAMIL_EDGE_RATE = "+15%"

ARABIC_VOICE_ENGINE = "edge"
ARABIC_EDGE_VOICE = "ar-SA-HamedNeural"
ARABIC_EDGE_RATE = "+0%"
AUTO_ARABIC_VOICE = True
# ==============================================================================

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
RUN_TEMP_DIR = tempfile.mkdtemp(prefix="tnpsc_run_", dir=BASE_DIR)
TEMP_AUDIO_DIR = os.path.join(RUN_TEMP_DIR, "temp_audio")
TEMP_FRAMES_DIR = os.path.join(RUN_TEMP_DIR, "temp_frames")

os.makedirs(OUTPUT_DIR, exist_ok=True)
os.makedirs(TEMP_AUDIO_DIR, exist_ok=True)
os.makedirs(TEMP_FRAMES_DIR, exist_ok=True)

ARABIC_CHAR_RE = re.compile(
    r"[\u0600-\u06FF\u0750-\u077F\u08A0-\u08FF\uFB50-\uFDFF\uFE70-\uFEFF]"
)


def cleanup_temp_files():
    print("\nCleaning up temporary files and folders...")
    if os.path.exists(RUN_TEMP_DIR):
        shutil.rmtree(RUN_TEMP_DIR, ignore_errors=True)
    print("Cleanup complete!")


def is_rtl_lang(lang_code: str) -> bool:
    return str(lang_code or "").lower() in {"ar", "ur"}


def _extract_opt_text(opt_val, lang_code: str) -> str:
    if isinstance(opt_val, dict):
        prefer_en = lang_code == "en"
        order = ["en", "ta"] if prefer_en else ["ta", "en"]
        for k in order:
            if str(opt_val.get(k, "")).strip():
                return str(opt_val[k]).strip()
        for v in opt_val.values():
            if str(v).strip():
                return str(v).strip()
        return ""
    return str(opt_val or "").strip()


def normalize_quiz_item(raw: dict, index: int, lang_code: str) -> dict:
    q_id = raw.get("id") or raw.get("Quiz_ID") or raw.get("quiz_id") or raw.get("ID") or (index + 1)
    q_type = str(raw.get("type") or "mcq").strip().lower()

    if lang_code == "en":
        question = raw.get("question_en") or raw.get("Question") or raw.get("question") or raw.get("question_ta") or ""
        tts_override = raw.get("tts_en") or raw.get("tts_text") or ""
    else:
        question = raw.get("question_ta") or raw.get("Question") or raw.get("question") or raw.get("question_en") or ""
        tts_override = raw.get("tts_ta") or raw.get("tts_text") or ""

    opts_raw = raw.get("options") if isinstance(raw.get("options"), dict) else {}
    opt_a = _extract_opt_text(opts_raw.get("A") or raw.get("Option_A") or raw.get("option_a"), lang_code)
    opt_b = _extract_opt_text(opts_raw.get("B") or raw.get("Option_B") or raw.get("option_b"), lang_code)
    opt_c = _extract_opt_text(opts_raw.get("C") or raw.get("Option_C") or raw.get("option_c"), lang_code)
    opt_d = _extract_opt_text(opts_raw.get("D") or raw.get("Option_D") or raw.get("option_d"), lang_code)

    correct = str(
        raw.get("marked_answer")
        or raw.get("answer")
        or raw.get("Correct_Option")
        or raw.get("correct_option")
        or raw.get("Answer")
        or "A"
    ).strip().upper()
    if correct not in {"A", "B", "C", "D"}:
        correct = "A"

    subject = str(raw.get("subject") or raw.get("Subject") or "PYQ-தமிழ் மொழி மற்றும் இலக்கியம்-2020").strip()
    pairs = raw.get("pairs") if isinstance(raw.get("pairs"), list) else []
    statements = raw.get("statements") if isinstance(raw.get("statements"), list) else []

    return {
        "Quiz_ID": q_id,
        "type": q_type,
        "Question": str(question).strip(),
        "Option_A": opt_a,
        "Option_B": opt_b,
        "Option_C": opt_c,
        "Option_D": opt_d,
        "Correct_Option": correct,
        "Subject": subject,
        "pairs": pairs,
        "statements": statements,
        "tts_override": str(tts_override).strip(),
    }


def load_quiz_records(json_path: str, csv_fallback_path: str, lang_code: str) -> list[dict]:
    if json_path and os.path.isfile(json_path):
        with open(json_path, "r", encoding="utf-8-sig") as f:
            data = json.load(f)

        if isinstance(data, dict):
            for key in ("questions", "quizzes", "items", "data"):
                if isinstance(data.get(key), list):
                    data = data[key]
                    break
            else:
                raise ValueError(f"JSON object in {json_path} does not contain a question list.")

        if not isinstance(data, list):
            raise ValueError(f"Expected a JSON list in {json_path}, got {type(data).__name__}.")

        return [normalize_quiz_item(item, i, lang_code) for i, item in enumerate(data)]

    if csv_fallback_path and os.path.isfile(csv_fallback_path):
        import pandas as pd
        print(f"[Info] JSON not found at {json_path}. Falling back to CSV: {csv_fallback_path}")
        df = pd.read_csv(csv_fallback_path, encoding="utf-8-sig").fillna("")
        rows = df.to_dict(orient="records")
        return [normalize_quiz_item(row, i, lang_code) for i, row in enumerate(rows)]

    raise FileNotFoundError(f"No quiz input found. Checked JSON: {json_path} and CSV: {csv_fallback_path}")


def get_audio_duration(file_path):
    cmd = [
        "ffprobe", "-v", "error", "-show_entries",
        "format=duration", "-of", "default=noprint_wrappers=1:nokey=1", file_path
    ]
    result = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    raw = (result.stdout or "").strip()
    try:
        dur = float(raw)
        if dur <= 0:
            raise ValueError(f"Non-positive audio duration for {file_path}")
        return dur
    except ValueError as exc:
        raise RuntimeError(f"ffprobe failed for {file_path}: {result.stderr.strip() or raw}") from exc


def resolve_lang_code(lang_value):
    raw = str(lang_value or "").strip()
    if not raw:
        return LANGUAGES_10["Tamil"]
    for name, code in LANGUAGES_10.items():
        if raw.lower() == name.lower():
            return code
    for code in LANGUAGES_10.values():
        if raw.lower() == code.lower():
            return code
    return LANGUAGES_10["Tamil"]


def get_tamil_voice_for_index(index):
    if not TAMIL_EDGE_VOICES:
        return "ta-IN-ValluvarNeural"
    return TAMIL_EDGE_VOICES[index % len(TAMIL_EDGE_VOICES)]


def has_arabic_text(*texts):
    joined = " ".join(str(t or "") for t in texts)
    return bool(ARABIC_CHAR_RE.search(joined))


def split_arabic_segments(text):
    clean = str(text or "").strip()
    if not clean:
        return []
    tokens = clean.split()
    segments = []
    for tok in tokens:
        tok_lang = "ar" if ARABIC_CHAR_RE.search(tok) else None
        if segments and segments[-1][0] == tok_lang:
            segments[-1] = (tok_lang, segments[-1][1] + " " + tok)
        else:
            segments.append((tok_lang, tok))
    return segments


def format_match_speech(pairs):
    if not pairs:
        return ""
    parts = []
    for p in pairs:
        if isinstance(p, dict):
            left = str(p.get("left", "")).strip()
            right = str(p.get("right", "")).strip()
            if left or right:
                parts.append(f"{left} - {right}.")
    return " ".join(parts)


def format_q_prompt(lang_code, q_text, opt_a, opt_b, opt_c, opt_d, q_type="mcq", tts_override="", pairs=None):
    if tts_override and not IGNORE_TTS_OVERRIDE:
        return tts_override

    pairs_part = ""
    if q_type == "match" and READ_MATCH_PAIRS_IN_VOICE:
        pairs_part = format_match_speech(pairs)

    opts_part = ""
    if READ_OPTIONS_IN_VOICE:
        labels = {
            "ar": ("أ", "ب", "ج", "د"),
            "ur": ("الف", "ب", "ج", "د"),
            "id": ("A", "B", "C", "D"),
            "bn": ("ক", "খ", "গ", "ঘ"),
            "hi": ("ए", "बी", "सी", "डी"),
            "en": ("Option A:", "Option B:", "Option C:", "Option D:"),
            "ml": ("എ", "ബി", "സി", "ഡി"),
            "ta": ("ஏ", "பி", "சி", "டி"),
            "kn": ("ಎ", "ಬಿ", "ಸಿ", "ಡಿ"),
            "fr": ("Option A :", "Option B :", "Option C :", "Option D :"),
        }.get(lang_code, ("ஏ", "பி", "சி", "டி"))
        chunks = []
        for lbl, val in zip(labels, (opt_a, opt_b, opt_c, opt_d)):
            clean_val = str(val or "").strip()
            if clean_val:
                chunks.append(f"{lbl} {clean_val}.")
        opts_part = " ".join(chunks)

    q_headers = {
        "ar": "السؤال.",
        "ur": "سوال۔",
        "id": "Pertanyaan.",
        "bn": "প্রশ্ন।",
        "hi": "प्रश्न।",
        "en": "Question.",
        "ml": "ചോദ്യം.",
        "ta": "கேள்வி .",
        "kn": "ಪ್ರಶ್ನೆ.",
        "fr": "Question.",
    }
    header = q_headers.get(lang_code, q_headers["ta"])
    return " ".join(x for x in (f"{header} {q_text}.", pairs_part, opts_part) if x).strip()


def format_ans_prompt(lang_code, correct, correct_text):
    prompts = {
        "ar": f"الإجابة الصحيحة هي {correct}، {correct_text}.",
        "ur": f"درست جواب {correct}، {correct_text} ہے۔",
        "id": f"Jawaban yang benar adalah {correct}, {correct_text}.",
        "bn": f"সঠিক উত্তর হল {correct}, {correct_text}।",
        "hi": f"सही उत्तर है {correct}, {correct_text}।",
        "en": f"The correct answer is {correct}, {correct_text}.",
        "ml": f"ശരിയായ ഉത്തരം {correct}, {correct_text}.",
        "ta": f"சரியான விடை {correct}, {correct_text}.",
        "kn": f"ಸರಿಯಾದ ಉತ್ತರ {correct}, {correct_text}.",
        "fr": f"La bonne réponse est {correct}, {correct_text}.",
    }
    return prompts.get(lang_code, prompts["ta"])


def discover_folder_backgrounds() -> list[str]:
    if not os.path.isdir(BG_FOLDER):
        return []
    found = []
    for n in range(1, MAX_FOLDER_BG_INDEX + 1):
        for ext in BG_EXTENSIONS:
            candidate = os.path.join(BG_FOLDER, f"bg_{n}{ext}")
            if os.path.isfile(candidate):
                found.append(candidate)
                break
    return found


def find_bg_image(bg_slot_index, available_bgs=None):
    bg_num = (bg_slot_index % MAX_FOLDER_BG_INDEX) + 1
    for ext in BG_EXTENSIONS:
        candidate = os.path.join(BG_FOLDER, f"bg_{bg_num}{ext}")
        if os.path.isfile(candidate):
            return candidate

    pool = available_bgs if available_bgs is not None else discover_folder_backgrounds()
    if pool:
        return pool[bg_slot_index % len(pool)]
    return None


def image_to_data_uri(img_path):
    if not img_path or not os.path.isfile(img_path):
        return None
    ext = os.path.splitext(img_path)[1].lower()
    mime = "image/jpeg" if ext in (".jpg", ".jpeg") else (
        "image/webp" if ext == ".webp" else "image/png"
    )
    with open(img_path, "rb") as f:
        b64 = base64.b64encode(f.read()).decode("ascii")
    return f"data:{mime};base64,{b64}"


def build_bg_html(bg_data_uri=None):
    if not bg_data_uri:
        return '<div class="bg-image-layer bg-solid-fallback"></div>'
    return f'<div class="bg-image-layer" style="background-image:url(\'{bg_data_uri}\');"></div>'


def compute_layout_metrics(fmt_key, question, opt_a, opt_b, opt_c, opt_d, q_type="mcq", pairs=None, statements=None):
    q_len = len(str(question or ""))
    opts_len = sum(len(str(x or "")) for x in (opt_a, opt_b, opt_c, opt_d))
    extra_len = 0
    if q_type == "match" and pairs:
        extra_len = sum(
            len(str(p.get("left", ""))) + len(str(p.get("right", "")))
            for p in pairs if isinstance(p, dict)
        ) * 2
    elif q_type == "statement" and statements:
        extra_len = sum(len(str(s)) for s in statements) * 2

    total_score = q_len + int(opts_len * 0.7) + extra_len

    if fmt_key == "16:9":
        if total_score > 420 or q_type == "match":
            return {
                "body_pad": "32px 60px 36px 60px",
                "gap": "14px",
                "q_pad": "20px 30px",
                "q_fs": 30,
                "q_lh": 1.28,
                "opt_pad": "14px 20px",
                "opt_min_h": 88,
                "opt_fs": 26,
                "opt_lh": 1.28,
                "badge": 52,
                "badge_fs": 28,
                "timer_pad": "8px 14px 8px 22px",
                "timer_badge": 64,
                "timer_fs": 38,
            }
        if total_score > 260:
            return {
                "body_pad": "36px 66px 42px 66px",
                "gap": "18px",
                "q_pad": "24px 34px",
                "q_fs": 35,
                "q_lh": 1.32,
                "opt_pad": "18px 24px",
                "opt_min_h": 102,
                "opt_fs": 30,
                "opt_lh": 1.32,
                "badge": 56,
                "badge_fs": 30,
                "timer_pad": "9px 14px 9px 25px",
                "timer_badge": 70,
                "timer_fs": 41,
            }
        return {
            "body_pad": "42px 72px 48px 72px",
            "gap": "20px",
            "q_pad": "28px 38px",
            "q_fs": 40,
            "q_lh": 1.38,
            "opt_pad": "22px 28px",
            "opt_min_h": 118,
            "opt_fs": 33,
            "opt_lh": 1.35,
            "badge": 60,
            "badge_fs": 32,
            "timer_pad": "10px 14px 10px 28px",
            "timer_badge": 74,
            "timer_fs": 44,
        }

    # 9:16 vertical layout metrics
    if total_score > 460 or q_type == "match":
        return {
            "body_pad": "40px 44px 48px 44px",
            "gap": "14px",
            "q_pad": "24px 28px",
            "q_fs": 30,
            "q_lh": 1.30,
            "opt_pad": "16px 22px",
            "opt_min_h": 0,
            "opt_fs": 27,
            "opt_lh": 1.30,
            "badge": 56,
            "badge_fs": 30,
            "timer_pad": "14px 26px",
            "timer_badge": 78,
            "timer_fs": 44,
        }
    if total_score > 300:
        return {
            "body_pad": "44px 48px 54px 48px",
            "gap": "16px",
            "q_pad": "28px 32px",
            "q_fs": 35,
            "q_lh": 1.35,
            "opt_pad": "20px 26px",
            "opt_min_h": 0,
            "opt_fs": 31,
            "opt_lh": 1.35,
            "badge": 60,
            "badge_fs": 32,
            "timer_pad": "18px 30px",
            "timer_badge": 88,
            "timer_fs": 50,
        }
    if total_score < 140:
        return {
            "body_pad": "56px 52px 68px 52px",
            "gap": "22px",
            "q_pad": "40px 42px",
            "q_fs": 46,
            "q_lh": 1.45,
            "opt_pad": "28px 32px",
            "opt_min_h": 0,
            "opt_fs": 37,
            "opt_lh": 1.40,
            "badge": 68,
            "badge_fs": 36,
            "timer_pad": "22px 36px",
            "timer_badge": 104,
            "timer_fs": 58,
        }
    return {
        "body_pad": "50px 50px 60px 50px",
        "gap": "18px",
        "q_pad": "34px 36px",
        "q_fs": 40,
        "q_lh": 1.40,
        "opt_pad": "22px 28px",
        "opt_min_h": 0,
        "opt_fs": 34,
        "opt_lh": 1.38,
        "badge": 64,
        "badge_fs": 34,
        "timer_pad": "20px 34px",
        "timer_badge": 96,
        "timer_fs": 54,
    }


def shared_bg_css():
    return """
        .bg-image-layer { position: absolute; inset: 0; z-index: 0; background-size: cover; background-position: center; background-repeat: no-repeat; pointer-events: none; }
        .bg-solid-fallback { background-color: #0b1120; }
        body > :not(.bg-image-layer) { position: relative; z-index: 2; }
        .match-table { width: 100%; border-collapse: collapse; margin-top: 6px; font-size: 24px; background: rgba(30, 41, 59, 0.58); border-radius: 14px; overflow: hidden; }
        .match-table td { padding: 7px 12px; border: 1.5px solid rgba(250, 204, 21, 0.30); color: #f8fafc; vertical-align: middle; }
        .match-table td:first-child { width: 48%; color: #fde047; font-weight: 700; }
        .stmt-list { margin-top: 6px; padding-left: 24px; display: flex; flex-direction: column; gap: 6px; font-size: 26px; color: #e2e8f0; }
        body.is-match .question-card { padding: 22px 28px; gap: 8px; }
        body.is-match .question-text { font-size: 32px; line-height: 1.28; }
        body.is-match .options-stack { gap: 10px; }
        body.is-match .option-card { padding: 14px 20px; }
        body.is-match .option-text { font-size: 27px; }
        body.is-match .timer-strip { padding: 14px 26px; }
        body.is-match .timer-badge { width: 76px; height: 76px; font-size: 42px; }
    """


def build_extra_body_html(q_type, pairs, statements):
    if q_type == "match" and pairs:
        rows_html = "".join(
            f"<tr><td><strong>{html.escape(str(p.get('left', '')))}</strong></td>"
            f"<td>{html.escape(str(p.get('right', '')))}</td></tr>"
            for p in pairs if isinstance(p, dict)
        )
        return f'<table class="match-table">{rows_html}</table>'
    if q_type == "statement" and statements:
        items_html = "".join(f"<li>{html.escape(str(s))}</li>" for s in statements)
        return f'<ol class="stmt-list">{items_html}</ol>'
    return ""


def generate_html_9x16(
    q_id, question, opt_a, opt_b, opt_c, opt_d, subject,
    highlight_opt=None, countdown_val=None, bg_data_uri=None, logo_data_uri=None,
    lang_code="ta", q_type="mcq", pairs=None, statements=None
):
    rtl = is_rtl_lang(lang_code)
    dir_attr = ' dir="rtl"' if rtl else ""
    text_align = "right" if rtl else "left"
    subj_align = "left" if rtl else "right"

    q_id_esc = html.escape(str(q_id))
    question_esc = html.escape(str(question))
    opt_a_esc = html.escape(str(opt_a))
    opt_b_esc = html.escape(str(opt_b))
    opt_c_esc = html.escape(str(opt_c))
    opt_d_esc = html.escape(str(opt_d))
    subject_esc = html.escape(str(subject))
    extra_html = build_extra_body_html(q_type, pairs, statements)
    m = compute_layout_metrics("9:16", question, opt_a, opt_b, opt_c, opt_d, q_type, pairs, statements)

    def get_option_classes(opt_letter):
        return "option-card option-correct" if highlight_opt == opt_letter else "option-card"

    bg_html = build_bg_html(bg_data_uri=bg_data_uri)
    logo_html = (
        f'<div class="top-bar-logo"><img src="{logo_data_uri}" alt="Logo" /></div>'
        if logo_data_uri else '<div class="top-bar-spacer"></div>'
    )
    timer_html = (
        f'<div class="timer-strip"><span class="timer-caption">TIME LEFT</span>'
        f'<span class="timer-badge">{html.escape(str(countdown_val))}</span></div>'
        if countdown_val is not None else ""
    )

    body_cls = "is-match" if q_type == "match" else ""
    return f"""<!DOCTYPE html>
<html{dir_attr}>
<head>
    <meta charset="UTF-8">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Tamil:wght@500;700;800&family=Noto+Sans+Arabic:wght@500;700;800&family=Noto+Sans+Bengali:wght@500;700;800&family=Noto+Sans+Devanagari:wght@500;700;800&family=Noto+Sans+Malayalam:wght@500;700;800&family=Noto+Sans+Kannada:wght@500;700;800&family=Noto+Sans:wght@500;700;800&display=swap" rel="stylesheet">
    <style>
        * {{ box-sizing: border-box; margin: 0; padding: 0; font-family: 'Noto Sans Tamil', 'Noto Sans Arabic', 'Noto Sans Bengali', 'Noto Sans Devanagari', 'Noto Sans Malayalam', 'Noto Sans Kannada', 'Noto Sans', sans-serif; }}
        body {{ position: relative; width: 1080px; height: 1920px; background-color: #0b1120; color: #f8fafc; display: flex; flex-direction: column; justify-content: space-between; padding: {m["body_pad"]}; gap: {m["gap"]}; overflow: hidden; }}
        {shared_bg_css()}
        .top-header {{ flex: 0 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 24px; min-height: 84px; padding: 4px; }}
        .top-bar-logo {{ flex: 0 0 auto; background: rgba(15, 23, 42, 0.84); padding: 10px 16px; border-radius: 18px; border: 2px solid rgba(250, 204, 21, 0.55); display: flex; align-items: center; justify-content: center; }}
        .top-bar-logo img {{ max-height: 70px; max-width: 190px; object-fit: contain; display: block; }}
        .top-bar-spacer {{ width: 4px; height: 70px; }}
        .subject-pill {{ flex: 1 1 auto; text-align: {subj_align}; font-size: 32px; font-weight: 800; color: #fde047; text-shadow: 0 3px 14px rgba(0, 0, 0, 0.95); }}
        .question-card {{ flex: 0 1 auto; min-height: 0; width: 100%; background: rgba(15, 23, 42, 0.90); backdrop-filter: blur(10px); border: 3px solid rgba(250, 204, 21, 0.36); border-radius: 28px; padding: {m["q_pad"]}; box-shadow: 0 16px 38px rgba(0, 0, 0, 0.45); display: flex; flex-direction: column; gap: 12px; }}
        .question-tag {{ display: inline-block; align-self: flex-start; background: rgba(250, 204, 21, 0.20); color: #fde047; border: 1.5px solid rgba(250, 204, 21, 0.55); border-radius: 999px; padding: 6px 20px; font-size: 24px; font-weight: 800; letter-spacing: 1px; }}
        .question-text {{ font-size: {m["q_fs"]}px; font-weight: 800; line-height: {m["q_lh"]}; color: #ffffff; text-align: {text_align}; }}
        .options-stack {{ flex: 0 1 auto; min-height: 0; width: 100%; display: flex; flex-direction: column; gap: {m["gap"]}; }}
        .option-card {{ min-height: 0; width: 100%; background: rgba(15, 23, 42, 0.88); border: 2.5px solid rgba(226, 232, 240, 0.32); border-radius: 24px; padding: {m["opt_pad"]}; display: flex; align-items: center; gap: 22px; }}
        .option-letter {{ flex: 0 0 {m["badge"]}px; height: {m["badge"]}px; border-radius: 16px; background: rgba(30, 41, 59, 0.95); border: 2px solid rgba(250, 204, 21, 0.55); color: #facc15; font-size: {m["badge_fs"]}px; font-weight: 800; display: flex; align-items: center; justify-content: center; }}
        .option-text {{ flex: 1 1 auto; font-size: {m["opt_fs"]}px; font-weight: 700; line-height: {m["opt_lh"]}; text-align: {text_align}; color: #f8fafc; }}
        .option-correct {{ background: rgba(34, 197, 94, 0.97); border: 4px solid #15803d; }}
        .option-correct .option-letter {{ background: #052e16; border-color: #052e16; color: #86efac; }}
        .option-correct .option-text {{ color: #052e16; font-weight: 800; }}
        .timer-strip {{ flex: 0 0 auto; margin-top: auto; width: 100%; background: rgba(15, 23, 42, 0.92); border: 3px solid #f59e0b; border-radius: 26px; padding: {m["timer_pad"]}; display: flex; align-items: center; justify-content: space-between; }}
        .timer-caption {{ font-size: 30px; font-weight: 800; letter-spacing: 2.5px; color: #fbbf24; }}
        .timer-badge {{ width: {m["timer_badge"]}px; height: {m["timer_badge"]}px; border-radius: 50%; background: #f59e0b; color: #0f172a; font-size: {m["timer_fs"]}px; font-weight: 800; display: flex; align-items: center; justify-content: center; }}
    </style>
</head>
<body class="{body_cls}">
    {bg_html}
    <div class="top-header">
        {logo_html}
        <div class="subject-pill">TNPSC | {subject_esc}</div>
    </div>
    <div class="question-card">
        <div class="question-tag">QUESTION {q_id_esc}</div>
        <div class="question-text">{question_esc}</div>
        {extra_html}
    </div>
    <div class="options-stack">
        {f'<div class="{get_option_classes("A")}"><div class="option-letter">A</div><div class="option-text">{opt_a_esc}</div></div>' if str(opt_a).strip() else ''}
        {f'<div class="{get_option_classes("B")}"><div class="option-letter">B</div><div class="option-text">{opt_b_esc}</div></div>' if str(opt_b).strip() else ''}
        {f'<div class="{get_option_classes("C")}"><div class="option-letter">C</div><div class="option-text">{opt_c_esc}</div></div>' if str(opt_c).strip() else ''}
        {f'<div class="{get_option_classes("D")}"><div class="option-letter">D</div><div class="option-text">{opt_d_esc}</div></div>' if str(opt_d).strip() else ''}
    </div>
    {timer_html}
</body>
</html>"""


def generate_html_16x9(
    q_id, question, opt_a, opt_b, opt_c, opt_d, subject,
    highlight_opt=None, countdown_val=None, bg_data_uri=None, logo_data_uri=None,
    lang_code="ta", q_type="mcq", pairs=None, statements=None
):
    rtl = is_rtl_lang(lang_code)
    dir_attr = ' dir="rtl"' if rtl else ""
    text_align = "right" if rtl else "left"

    q_id_esc = html.escape(str(q_id))
    question_esc = html.escape(str(question))
    opt_a_esc = html.escape(str(opt_a))
    opt_b_esc = html.escape(str(opt_b))
    opt_c_esc = html.escape(str(opt_c))
    opt_d_esc = html.escape(str(opt_d))
    subject_esc = html.escape(str(subject))
    extra_html = build_extra_body_html(q_type, pairs, statements)
    m = compute_layout_metrics("16:9", question, opt_a, opt_b, opt_c, opt_d, q_type, pairs, statements)

    def get_option_classes(opt_letter):
        return "option-card option-correct" if highlight_opt == opt_letter else "option-card"

    bg_html = build_bg_html(bg_data_uri=bg_data_uri)
    logo_html = (
        f'<div class="top-bar-logo"><img src="{logo_data_uri}" alt="Logo" /></div>'
        if logo_data_uri else '<div class="top-bar-spacer"></div>'
    )
    timer_html = (
        f'<div class="timer-pill"><span class="timer-caption">TIME</span>'
        f'<span class="timer-badge">{html.escape(str(countdown_val))}</span></div>'
        if countdown_val is not None else ""
    )

    body_cls = "is-match" if q_type == "match" else ""
    return f"""<!DOCTYPE html>
<html{dir_attr}>
<head>
    <meta charset="UTF-8">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Tamil:wght@500;700;800&family=Noto+Sans+Arabic:wght@500;700;800&family=Noto+Sans+Bengali:wght@500;700;800&family=Noto+Sans+Devanagari:wght@500;700;800&family=Noto+Sans+Malayalam:wght@500;700;800&family=Noto+Sans+Kannada:wght@500;700;800&family=Noto+Sans:wght@500;700;800&display=swap" rel="stylesheet">
    <style>
        * {{ box-sizing: border-box; margin: 0; padding: 0; font-family: 'Noto Sans Tamil', 'Noto Sans Arabic', 'Noto Sans Bengali', 'Noto Sans Devanagari', 'Noto Sans Malayalam', 'Noto Sans Kannada', 'Noto Sans', sans-serif; }}
        body {{ position: relative; width: 1920px; height: 1080px; background-color: #0b1120; color: #f8fafc; display: flex; flex-direction: column; justify-content: space-between; padding: {m["body_pad"]}; gap: {m["gap"]}; overflow: hidden; }}
        {shared_bg_css()}
        .top-header {{ flex: 0 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 28px; min-height: 78px; }}
        .top-left {{ display: flex; align-items: center; gap: 24px; }}
        .top-bar-logo {{ background: rgba(15, 23, 42, 0.84); padding: 8px 14px; border-radius: 16px; border: 2px solid rgba(250, 204, 21, 0.55); display: flex; align-items: center; justify-content: center; }}
        .top-bar-logo img {{ max-height: 62px; max-width: 170px; object-fit: contain; display: block; }}
        .top-bar-spacer {{ width: 4px; height: 62px; }}
        .subject-pill {{ font-size: 30px; font-weight: 800; color: #fde047; text-shadow: 0 3px 14px rgba(0, 0, 0, 0.95); }}
        .timer-pill {{ flex: 0 0 auto; display: flex; align-items: center; gap: 18px; background: rgba(15, 23, 42, 0.92); border: 3px solid #f59e0b; border-radius: 999px; padding: {m["timer_pad"]}; }}
        .timer-caption {{ font-size: 24px; font-weight: 800; letter-spacing: 2px; color: #fbbf24; }}
        .timer-badge {{ width: {m["timer_badge"]}px; height: {m["timer_badge"]}px; border-radius: 50%; background: #f59e0b; color: #0f172a; font-size: {m["timer_fs"]}px; font-weight: 800; display: flex; align-items: center; justify-content: center; }}
        .question-card {{ flex: 0 1 auto; min-height: 0; width: 100%; background: rgba(15, 23, 42, 0.90); border: 3px solid rgba(250, 204, 21, 0.36); border-radius: 26px; padding: {m["q_pad"]}; display: flex; flex-direction: column; gap: 10px; }}
        .question-tag {{ display: inline-block; align-self: flex-start; background: rgba(250, 204, 21, 0.20); color: #fde047; border: 1.5px solid rgba(250, 204, 21, 0.55); border-radius: 999px; padding: 5px 18px; font-size: 21px; font-weight: 800; }}
        .question-text {{ font-size: {m["q_fs"]}px; font-weight: 800; line-height: {m["q_lh"]}; color: #ffffff; text-align: {text_align}; }}
        .options-grid {{ flex: 0 1 auto; min-height: 0; width: 100%; display: grid; grid-template-columns: 1fr 1fr; gap: {m["gap"]}; }}
        .option-card {{ min-height: {m["opt_min_h"]}px; background: rgba(15, 23, 42, 0.88); border: 2.5px solid rgba(226, 232, 240, 0.32); border-radius: 22px; padding: {m["opt_pad"]}; display: flex; align-items: center; gap: 20px; }}
        .option-letter {{ flex: 0 0 {m["badge"]}px; height: {m["badge"]}px; border-radius: 16px; background: rgba(30, 41, 59, 0.95); border: 2px solid rgba(250, 204, 21, 0.55); color: #facc15; font-size: {m["badge_fs"]}px; font-weight: 800; display: flex; align-items: center; justify-content: center; }}
        .option-text {{ flex: 1 1 auto; font-size: {m["opt_fs"]}px; font-weight: 700; line-height: {m["opt_lh"]}; text-align: {text_align}; color: #f8fafc; }}
        .option-correct {{ background: rgba(34, 197, 94, 0.97); border: 4px solid #15803d; }}
        .option-correct .option-letter {{ background: #052e16; border-color: #052e16; color: #86efac; }}
        .option-correct .option-text {{ color: #052e16; font-weight: 800; }}
    </style>
</head>
<body class="{body_cls}">
    {bg_html}
    <div class="top-header">
        <div class="top-left">
            {logo_html}
            <div class="subject-pill">TNPSC | {subject_esc}</div>
        </div>
        {timer_html}
    </div>
    <div class="question-card">
        <div class="question-tag">QUESTION {q_id_esc}</div>
        <div class="question-text">{question_esc}</div>
        {extra_html}
    </div>
    <div class="options-grid">
        <div class="{get_option_classes('A')}"><div class="option-letter">A</div><div class="option-text">{opt_a_esc}</div></div>
        <div class="{get_option_classes('B')}"><div class="option-letter">B</div><div class="option-text">{opt_b_esc}</div></div>
        <div class="{get_option_classes('C')}"><div class="option-letter">C</div><div class="option-text">{opt_c_esc}</div></div>
        <div class="{get_option_classes('D')}"><div class="option-letter">D</div><div class="option-text">{opt_d_esc}</div></div>
    </div>
</body>
</html>"""


def generate_html_for_format(fmt_key, *args, **kwargs):
    if fmt_key == "16:9":
        return generate_html_16x9(*args, **kwargs)
    return generate_html_9x16(*args, **kwargs)


def _is_valid_audio(path):
    if not os.path.isfile(path) or os.path.getsize(path) <= 0:
        return False
    try:
        get_audio_duration(path)
        return True
    except Exception:
        return False


async def _synth_arabic_segment(text, out_mp3):
    if ARABIC_VOICE_ENGINE.lower() == "edge":
        try:
            import edge_tts
            comm = edge_tts.Communicate(text=text, voice=ARABIC_EDGE_VOICE, rate=ARABIC_EDGE_RATE)
            await comm.save(out_mp3)
            if _is_valid_audio(out_mp3):
                return
            if os.path.exists(out_mp3):
                os.remove(out_mp3)
        except Exception as exc:
            print(f"  [Info] Edge Neural Arabic TTS fallback to gTTS: {exc}")
            if os.path.exists(out_mp3):
                os.remove(out_mp3)
    await asyncio.to_thread(lambda: gTTS(text=text, lang="ar", slow=False).save(out_mp3))


async def _synth_tamil_segment(text, out_mp3, tamil_voice=None):
    selected_voice = tamil_voice or get_tamil_voice_for_index(0)
    if TAMIL_VOICE_ENGINE.lower() == "edge":
        try:
            import edge_tts
            comm = edge_tts.Communicate(text=text, voice=selected_voice, rate=TAMIL_EDGE_RATE)
            await comm.save(out_mp3)
            if _is_valid_audio(out_mp3):
                return
            if os.path.exists(out_mp3):
                os.remove(out_mp3)
        except Exception as exc:
            print(f"  [Info] Edge Neural Tamil TTS ({selected_voice}) fallback to gTTS: {exc}")
            if os.path.exists(out_mp3):
                os.remove(out_mp3)
    await asyncio.to_thread(lambda: gTTS(text=text, lang="ta", slow=False).save(out_mp3))


async def _synth_non_arabic_segment(text, out_mp3, lang_code, tamil_voice=None):
    if lang_code == "ta":
        await _synth_tamil_segment(text, out_mp3, tamil_voice=tamil_voice)
        return
    await asyncio.to_thread(lambda: gTTS(text=text, lang=lang_code, slow=False).save(out_mp3))


async def create_tts_audio(text, output_file, lang_code="ta", default_lang="ta", tamil_voice=None):
    if lang_code == "ar":
        await _synth_arabic_segment(text, output_file)
        return
    if not AUTO_ARABIC_VOICE or not has_arabic_text(text):
        await _synth_non_arabic_segment(text, output_file, lang_code=lang_code, tamil_voice=tamil_voice)
        return

    segments = split_arabic_segments(text)
    part_files = []
    for i, (seg_kind, seg_text) in enumerate(segments):
        part_mp3 = f"{output_file}.part_{i}.mp3"
        if seg_kind == "ar":
            await _synth_arabic_segment(seg_text, part_mp3)
        else:
            await _synth_non_arabic_segment(seg_text, part_mp3, lang_code=default_lang, tamil_voice=tamil_voice)
        part_files.append(part_mp3)

    if len(part_files) == 1:
        shutil.move(part_files[0], output_file)
        return

    list_txt = f"{output_file}.parts.txt"
    with open(list_txt, "w", encoding="utf-8") as f:
        for pf in part_files:
            safe_p = os.path.abspath(pf).replace("\\", "/")
            f.write(f"file '{safe_p}'\n")

    cmd = ["ffmpeg", "-y", "-f", "concat", "-safe", "0", "-i", list_txt, "-c:a", "libmp3lame", "-q:a", "2", output_file]
    res = await asyncio.to_thread(subprocess.run, cmd, capture_output=True, text=True)
    for pf in part_files + [list_txt]:
        if os.path.exists(pf):
            os.remove(pf)
    if res.returncode != 0:
        raise RuntimeError(f"FFmpeg Arabic segment join error:\n{res.stderr}")


def create_beep_step_audio(output_file, freq=1000, beep_sec=0.14, total_sec=1.0):
    filter_str = (
        f"sine=frequency={freq}:duration={beep_sec},"
        f"afade=t=in:st=0:d=0.01,afade=t=out:st={max(0.01, beep_sec - 0.02)}:d=0.02,"
        f"apad=whole_dur={total_sec},atrim=duration={total_sec},"
        f"aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=stereo"
    )
    cmd = ["ffmpeg", "-y", "-f", "lavfi", "-i", filter_str, "-c:a", "aac", output_file]
    res = subprocess.run(cmd, capture_output=True, text=True)
    if res.returncode != 0:
        raise RuntimeError(f"FFmpeg beep error:\n{res.stderr}")


async def render_frame(page, html_str, img_path):
    await page.set_content(html_str, wait_until="domcontentloaded")
    try:
        await asyncio.wait_for(page.evaluate("async () => { await document.fonts.ready; }"), timeout=5.0)
    except asyncio.TimeoutError:
        pass

    await page.evaluate("""() => {
        const body = document.body;
        const qText = document.querySelector('.question-text');
        const qCard = document.querySelector('.question-card');
        const optCards = [...document.querySelectorAll('.option-card')];
        const optTexts = [...document.querySelectorAll('.option-text')];
        const stacks = [...document.querySelectorAll('.options-stack, .options-grid')];
        const matchCells = [...document.querySelectorAll('.match-table td')];

        let guard = 0;
        while (body.scrollHeight > body.clientHeight + 2 && guard < 22) {
            guard += 1;
            if (qText) {
                const cur = parseFloat(getComputedStyle(qText).fontSize);
                if (cur > 24) qText.style.fontSize = (cur - 2) + 'px';
            }
            for (const el of optTexts) {
                const cur = parseFloat(getComputedStyle(el).fontSize);
                if (cur > 22) el.style.fontSize = (cur - 1.5) + 'px';
            }
            for (const el of matchCells) {
                const cur = parseFloat(getComputedStyle(el).fontSize);
                if (cur > 18) el.style.fontSize = (cur - 1.5) + 'px';
            }
            for (const el of optCards) {
                const curPad = parseFloat(getComputedStyle(el).paddingTop);
                if (curPad > 10) {
                    el.style.paddingTop = (curPad - 2) + 'px';
                    el.style.paddingBottom = (curPad - 2) + 'px';
                }
            }
            for (const el of stacks) {
                const curGap = parseFloat(getComputedStyle(el).gap);
                if (curGap > 8) el.style.gap = (curGap - 2) + 'px';
            }
            if (qCard) {
                const curPad = parseFloat(getComputedStyle(qCard).paddingTop);
                if (curPad > 14) {
                    qCard.style.paddingTop = (curPad - 3) + 'px';
                    qCard.style.paddingBottom = (curPad - 3) + 'px';
                }
            }
        }
    }""")
    await page.screenshot(path=img_path)


async def prepare_quiz_audio(item, index, lang_code):
    q_text = item["Question"]
    opt_a = item["Option_A"]
    opt_b = item["Option_B"]
    opt_c = item["Option_C"]
    opt_d = item["Option_D"]
    correct = item["Correct_Option"]
    correct_text = {"A": opt_a, "B": opt_b, "C": opt_c, "D": opt_d}.get(correct, "")
    tamil_voice = get_tamil_voice_for_index(index) if lang_code == "ta" else None

    raw_main_audio = os.path.join(TEMP_AUDIO_DIR, f"q_{index}_main_raw.mp3")
    raw_ans_audio = os.path.join(TEMP_AUDIO_DIR, f"q_{index}_ans_raw.mp3")

    await create_tts_audio(
        format_q_prompt(lang_code, q_text, opt_a, opt_b, opt_c, opt_d, item["type"], item["tts_override"], pairs=item.get("pairs")),
        raw_main_audio, lang_code=lang_code, default_lang=lang_code, tamil_voice=tamil_voice
    )
    await create_tts_audio(
        format_ans_prompt(lang_code, correct, correct_text),
        raw_ans_audio, lang_code=lang_code, default_lang=lang_code, tamil_voice=tamil_voice
    )

    countdown_steps = list(range(TIMER_SECONDS, 0, -1))
    countdown_audios = []
    for sec in countdown_steps:
        c_aud = os.path.join(TEMP_AUDIO_DIR, f"q_{index}_count_{sec}_beep.m4a")
        step_freq = int(BEEP_FREQ * 1.25) if sec == 1 else BEEP_FREQ
        create_beep_step_audio(c_aud, freq=step_freq, beep_sec=BEEP_DURATION, total_sec=1.0)
        countdown_audios.append(c_aud)

    return raw_main_audio, raw_ans_audio, countdown_steps, countdown_audios


async def build_quiz_clip_for_format(
    page, item, index, fmt_key, lang_code, voice_speed, logo_uri, bg_uri,
    raw_main_audio, raw_ans_audio, countdown_steps, countdown_audios
):
    preset = FORMAT_PRESETS[fmt_key]
    v_w, v_h, aspect_lbl, tag = preset["width"], preset["height"], preset["aspect"], preset["tag"]

    q_id = item["Quiz_ID"]
    q_text = item["Question"]
    opt_a = item["Option_A"]
    opt_b = item["Option_B"]
    opt_c = item["Option_C"]
    opt_d = item["Option_D"]
    correct = item["Correct_Option"]
    subject = item["Subject"]

    img_base = os.path.join(TEMP_FRAMES_DIR, f"q_{index}_{tag}_base.png")
    img_ans = os.path.join(TEMP_FRAMES_DIR, f"q_{index}_{tag}_ans.png")

    await render_frame(
        page,
        generate_html_for_format(
            fmt_key, q_id, q_text, opt_a, opt_b, opt_c, opt_d, subject,
            bg_data_uri=bg_uri, logo_data_uri=logo_uri, lang_code=lang_code,
            q_type=item["type"], pairs=item["pairs"], statements=item["statements"]
        ),
        img_base
    )

    countdown_imgs = []
    for sec in countdown_steps:
        c_img = os.path.join(TEMP_FRAMES_DIR, f"q_{index}_{tag}_count_{sec}.png")
        await render_frame(
            page,
            generate_html_for_format(
                fmt_key, q_id, q_text, opt_a, opt_b, opt_c, opt_d, subject,
                countdown_val=sec, bg_data_uri=bg_uri, logo_data_uri=logo_uri,
                lang_code=lang_code, q_type=item["type"],
                pairs=item["pairs"], statements=item["statements"]
            ),
            c_img
        )
        countdown_imgs.append(c_img)

    await render_frame(
        page,
        generate_html_for_format(
            fmt_key, q_id, q_text, opt_a, opt_b, opt_c, opt_d, subject,
            highlight_opt=correct, bg_data_uri=bg_uri, logo_data_uri=logo_uri,
            lang_code=lang_code, q_type=item["type"],
            pairs=item["pairs"], statements=item["statements"]
        ),
        img_ans
    )

    dur_main = get_audio_duration(raw_main_audio) / voice_speed
    dur_ans = (get_audio_duration(raw_ans_audio) / voice_speed) + 0.3
    clip_path = os.path.join(TEMP_FRAMES_DIR, f"part_{index}_{tag}.mp4")

    inputs = ["-loop", "1", "-t", str(dur_main), "-i", img_base]
    for c_img in countdown_imgs:
        inputs.extend(["-loop", "1", "-t", "1.0", "-i", c_img])
    inputs.extend(["-loop", "1", "-t", str(dur_ans), "-i", img_ans, "-i", raw_main_audio])
    for c_aud in countdown_audios:
        inputs.extend(["-i", c_aud])
    inputs.extend(["-i", raw_ans_audio])

    num_c = len(countdown_steps)
    main_aud_idx = num_c + 2
    count_aud_start_idx = num_c + 3
    ans_aud_idx = num_c + 3 + num_c

    video_streams = ["[0:v]"] + [f"[{i}:v]" for i in range(1, num_c + 1)] + [f"[{num_c + 1}:v]"]
    v_concat = "".join(video_streams) + f"concat=n={len(video_streams)}:v=1:a=0[v_raw]"
    v_scale = f"[v_raw]scale={v_w}:{v_h}:force_original_aspect_ratio=decrease,pad={v_w}:{v_h}:(ow-iw)/2:(oh-ih)/2,setsar=1[v]"

    audio_filters = [
        f"[{main_aud_idx}:a]atempo={voice_speed},aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=stereo[a_main]"
    ]
    audio_labels = ["[a_main]"]
    for idx_c in range(num_c):
        src_idx = count_aud_start_idx + idx_c
        lbl = f"[a_c{idx_c}]"
        audio_filters.append(f"[{src_idx}:a]aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=stereo,atrim=duration=1.0{lbl}")
        audio_labels.append(lbl)
    audio_filters.append(
        f"[{ans_aud_idx}:a]atempo={voice_speed},aformat=sample_fmts=fltp:sample_rates=44100:channel_layouts=stereo[a_ans]"
    )
    audio_labels.append("[a_ans]")

    filter_complex_str = ";".join([v_concat, v_scale] + audio_filters + ["".join(audio_labels) + f"concat=n={len(audio_labels)}:v=0:a=1[a]"])

    cmd = [
        "ffmpeg", "-y", *inputs, "-filter_complex", filter_complex_str,
        "-map", "[v]", "-map", "[a]", "-aspect", aspect_lbl,
        "-c:v", "libx264", "-preset", "ultrafast", "-pix_fmt", "yuv420p",
        "-c:a", "aac", clip_path
    ]
    res = subprocess.run(cmd, capture_output=True, text=True)
    if res.returncode != 0:
        raise RuntimeError(f"FFmpeg clip error on Quiz #{q_id} ({fmt_key}):\n{res.stderr}")
    return clip_path


def concat_clips_to_video(clip_paths, list_path, output_path, fmt_label):
    if not clip_paths:
        return
    with open(list_path, "w", encoding="utf-8") as f:
        for file in clip_paths:
            safe_path = os.path.abspath(file).replace("\\", "/")
            f.write(f"file '{safe_path}'\n")

    concat_cmd = [
        "ffmpeg", "-y", "-f", "concat", "-safe", "0", "-i", list_path,
        "-c:v", "libx264", "-preset", "veryfast", "-crf", "20", "-pix_fmt", "yuv420p",
        "-c:a", "aac", "-b:a", "192k", "-ar", "44100", "-movflags", "+faststart", output_path
    ]
    res = subprocess.run(concat_cmd, capture_output=True, text=True)
    if res.returncode != 0:
        raise RuntimeError(f"FFmpeg concat error ({fmt_label}):\n{res.stderr}")
    print(f"\nDone! {fmt_label} video saved: {output_path}")


async def main():
    all_done = False
    try:
        active_formats = [f for f in EXPORT_FORMATS if f in FORMAT_PRESETS]
        assert active_formats, "EXPORT_FORMATS must include '9:16' and/or '16:9'."

        lang_code = resolve_lang_code(VOICE_LANGUAGE)
        voice_speed = max(0.5, min(2.0, float(VOICE_SPEED)))

        records = load_quiz_records(JSON_FILE, CSV_FILE, lang_code)
        start_zero = max(0, int(START_QUIZ_INDEX) - 1)
        end_zero = min(len(records), start_zero + int(QUIZZES_COUNT))
        batch = records[start_zero:end_zero]
        if not batch:
            raise ValueError(f"No quiz records in range {START_QUIZ_INDEX}..{START_QUIZ_INDEX + QUIZZES_COUNT - 1}.")
        null_ans = sum(1 for r in batch if not str(r.get("Correct_Option") or "").strip())
        if null_ans:
            print(f"[Warning] {null_ans} item(s) in batch have no explicit answer; falling back to 'A'.")

        safe_lang = str(VOICE_LANGUAGE).strip().replace(" ", "_")

        available_bgs = discover_folder_backgrounds()
        print(f"Found {len(available_bgs)} background image(s) in {BG_FOLDER} (up to bg_{MAX_FOLDER_BG_INDEX}).")

        logo_uri = image_to_data_uri(LOGO_FILE)
        if not logo_uri:
            print(f"Warning: Logo not found at {LOGO_FILE}. Proceeding without logo.")

        clips_by_format = {fmt: [] for fmt in active_formats}

        async with async_playwright() as p:
            browser = await p.chromium.launch()
            pages = {}
            for fmt in active_formats:
                preset = FORMAT_PRESETS[fmt]
                pages[fmt] = await browser.new_page(viewport={"width": preset["width"], "height": preset["height"]})

            for step_i, item in enumerate(batch):
                global_idx = start_zero + step_i
                bg_found = find_bg_image(global_idx, available_bgs=available_bgs)
                bg_uri = image_to_data_uri(bg_found) if bg_found else None
                bg_label = os.path.basename(bg_found) if bg_found else "solid_fallback"
                print(
                    f"\nProcessing Quiz #{item['Quiz_ID']} ({step_i + 1}/{len(batch)}) | "
                    f"Formats: {', '.join(active_formats)} | Lang: {VOICE_LANGUAGE} ({lang_code}) | BG: {bg_label}"
                )

                raw_main, raw_ans, c_steps, c_audios = await prepare_quiz_audio(item, global_idx, lang_code)

                for fmt in active_formats:
                    clip = await build_quiz_clip_for_format(
                        pages[fmt], item, global_idx, fmt, lang_code, voice_speed, logo_uri, bg_uri,
                        raw_main, raw_ans, c_steps, c_audios
                    )
                    clips_by_format[fmt].append(clip)
                    print(f"  -> Built {fmt} clip")

            await browser.close()

        for fmt in active_formats:
            tag = FORMAT_PRESETS[fmt]["tag"]
            fmt_clips = clips_by_format[fmt]
            total_clips = len(fmt_clips)

            if fmt == "9:16" and VERTICAL_CHUNK_SIZE > 0:
                total_parts = math.ceil(total_clips / VERTICAL_CHUNK_SIZE)
                for part_idx in range(total_parts):
                    start_i = part_idx * VERTICAL_CHUNK_SIZE
                    end_i = min(start_i + VERTICAL_CHUNK_SIZE, total_clips)
                    q_start = start_zero + start_i + 1
                    q_end = start_zero + end_i
                    chunk_clips = fmt_clips[start_i:end_i]
                    list_path = os.path.join(TEMP_FRAMES_DIR, f"concat_list_{tag}_part{part_idx + 1}.txt")
                    output_path = os.path.join(
                        OUTPUT_DIR,
                        f"TNPSC_Q{q_start}-Q{q_end}_Part{part_idx + 1}of{total_parts}_{tag}_{safe_lang}_{lang_code}_{TIMER_SECONDS}s_beep_{voice_speed}x.mp4"
                    )
                    concat_clips_to_video(chunk_clips, list_path, output_path, f"9:16 Part {part_idx + 1}/{total_parts} (Q{q_start}-Q{q_end})")
            else:
                q_start = start_zero + 1
                q_end = start_zero + total_clips
                list_path = os.path.join(TEMP_FRAMES_DIR, f"concat_list_{tag}.txt")
                output_path = os.path.join(
                    OUTPUT_DIR,
                    f"TNPSC_Q{q_start}-Q{q_end}_{total_clips}_Quizzes_{tag}_{safe_lang}_{lang_code}_{TIMER_SECONDS}s_beep_{voice_speed}x.mp4"
                )
                concat_clips_to_video(fmt_clips, list_path, output_path, f"{fmt} Full (Q{q_start}-Q{q_end})")

        all_done = True

    finally:
        if CLEANUP_TEMP_ON_ERROR or all_done:
            cleanup_temp_files()


if __name__ == "__main__":
    asyncio.run(main())
