# claude-code-project

Ad material for the Pharmino Academy Exam Month course.

- `exam-month-ads/`: the finished reel, cover, stories and poster.
- `exam-month-ads/source/`: the pages they are made from.

To rebuild, run these in `exam-month-ads/source/` (needs Node with Playwright, and ffmpeg):

```
node st.js
node reel.js
ffmpeg -framerate 30 -i f/%04d.jpg -i a.wav -c:v libx264 -crf 17 -pix_fmt yuv420p -c:a aac -shortest out/Reel-3-Questions.mp4
```
