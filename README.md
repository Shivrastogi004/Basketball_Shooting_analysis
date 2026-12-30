# Basketball shot analysis

Upload a video of a basketball shot and get your form scored out of five, with your pose drawn on every frame.

> A team project. This is a fork of [ps0821/Basketball-analysis](https://github.com/ps0821/Basketball-analysis), the original repository by Palak Seth, who made the commits here.

## What it checks

MediaPipe finds the player's joints in each frame, and the app measures five things from them:

| Check | How it is measured |
|:--|:--|
| **Feet** | Distance between the feet compared with the shoulders |
| **Elbow** | Angle from shoulder to elbow to wrist, ideally 45° to 90° |
| **Jump** | Knee angles on both legs |
| **Follow-through** | Wrist, elbow and shoulder angles on both arms |
| **Ball path** | Finds the ball by its orange colour and checks how high it is |

The result is an annotated video, a score out of five, and the areas to improve.

## Built with

Python, Flask, Flask-Login, SQLAlchemy, MediaPipe, OpenCV, NumPy and pandas

## Where to look

- [`basketball/video_analysis.py`](basketball/video_analysis.py): the pose measurements and scoring
- [`basketball/routes.py`](basketball/routes.py): sign-in, video upload and dashboards

## Run it

```bash
git clone https://github.com/Shivrastogi004/Basketball_Shooting_analysis.git
cd Basketball_Shooting_analysis
pip install -r requirements.txt
python -m basketball.app
```

## Known limits

It works best with one player, a side view and an orange ball. The angle limits are fixed, so they don't adjust to a player's height or style.
