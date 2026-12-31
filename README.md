# Tamil Quiz Video Creator (GitHub Actions)

This project adapts the uploaded Python quiz-video generator for cloud execution in GitHub Actions.

## What it creates

- Tamil voice-over (Edge Neural Tamil voices, with gTTS fallback).
- Both video layouts: **9:16** and **16:9**.
- Question, options, 5-second countdown beeps, and correct-answer highlight.
- MP4 files attached to the completed GitHub Actions run as an artifact.

The original quiz rendering and audio/video pipeline is retained. The Windows-only paths were replaced with repository-relative paths.

## Repository layout

```text
.
├── .github/
│   └── workflows/
│       └── create-videos.yml
├── assets/
│   ├── bg_1.png
│   ├── bg_2.png
│   └── Icon.png
├── input/
│   └── quiz.json
├── output/                 # generated MP4s (created by the workflow)
├── quiz_video_creator.py
└── requirements.txt
```

`assets/` backgrounds and `Icon.png` are optional. If no background is found, the script uses its dark solid background; if no logo is found, it renders without a logo.

## Add your quiz JSON

1. Open your GitHub repository.
2. Open the `input` folder (create it if needed).
3. Choose **Add file → Upload files**.
4. Upload your JSON file and commit the change.

A push that changes `input/**` automatically starts video creation. If multiple JSON files are present, the automatic run selects the first file alphabetically. For predictable runs, keep one active JSON file in `input/`.

The JSON can be either a top-level array or an object containing one of these list keys: `questions`, `quizzes`, `items`, or `data`.

Each quiz record should use the fields understood by the source script, such as:
- `question_ta` or `Question` / `question`
- `options` with `A`, `B`, `C`, `D`, or `Option_A` ... `Option_D`
- `answer`, `marked_answer`, or `Correct_Option` (`A`, `B`, `C`, or `D`)
- optional `id`, `type`, `subject`, `pairs`, `statements`

Example:

```json
[
  {
    "id": 1,
    "type": "mcq",
    "question_ta": "தமிழ்நாட்டின் தலைநகரம் எது?",
    "options": {
      "A": "சென்னை",
      "B": "மதுரை",
      "C": "கோயம்புத்தூர்",
      "D": "திருச்சி"
    },
    "answer": "A",
    "subject": "பொது அறிவு"
  }
]
```

## Run manually

1. Open the repository's **Actions** tab.
2. Select **Create Tamil quiz videos**.
3. Click **Run workflow**.
4. Enter the JSON path, for example `input/day2_100_quiz.json`.
5. Start the run.

## Download your videos

When the run finishes successfully:
1. Open the workflow run.
2. Scroll to **Artifacts**.
3. Download `tamil-quiz-videos-N`.

The archive contains the generated `.mp4` files. GitHub-hosted runners are temporary; outputs are saved as workflow artifacts, not automatically committed back into your repository. Artifacts are retained for 14 days by this workflow.

## Configuration

Edit the constants near the top of `quiz_video_creator.py`:
- `START_QUIZ_INDEX`: first quiz number (1-based).
- `QUIZZES_COUNT`: maximum number of records to process.
- `VERTICAL_CHUNK_SIZE`: number of questions per 9:16 output video.
- `TIMER_SECONDS`: countdown duration.
- `VOICE_SPEED`: voice speed.

The workflow currently runs Tamil only and exports both formats. For long batches, generation may take a while; GitHub Actions usage and runtime limits depend on your GitHub plan and repository settings.

## Important

- This workflow renders videos; it does not publish them to YouTube.
- The uploaded Python source uses online TTS services and Google Fonts, so the runner needs internet access.
- Do not put passwords, API keys, or other secrets in the JSON file or repository.
