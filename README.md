# Lift Cycle

A phone-first workout tracker for following a multi-day training split. You open it at the gym, see today's exercises with their targets and technique notes, log weight and reps for each set, and track your progress over time.

The whole app is a single `index.html` file: no build step, no framework, no dependencies, no server.

---

## Features

### Today: log the workout in front of you
- **Day-by-day cycle.** The app remembers where you are in your plan and opens on the next day. Swipe the day chips to look ahead or train a different day.
- **Clear targets.** Each exercise card shows the muscle group, sets × reps, and the technique note (for example "To failure + partial reps").
- **Fast set logging.** Enter weight and reps and tick ✓. Last session's numbers show in grey, and ticking an empty set fills them in.
- **Progressive overload hint.** If you hit the top of the rep range on every set last time, the app suggests adding weight.
- **Rest timer.** Starts automatically when you tick a set (you can turn this off). It has ±15 s controls and a beep and vibration when rest is over.
- **Flexible sessions.** Add or remove sets, add an extra exercise for today only, and write notes for each exercise.
- **Workout summary.** When you finish, you see total sets, volume, duration, and any **new personal records**.

### Movement guides
- **Animated stick figures.** Each exercise gets a small animation of the movement, picked automatically from the exercise name. More than 40 movement patterns are built in: presses, rows, curls, squats, deadlifts, raises and more.
- **Demo videos.** Exercises in the built-in split link to the exact timestamp in a demo video. Any other exercise gets a YouTube search for proper form. You can also attach your own video link to any exercise.

### Progress
- Weekly stats: workouts, sets, volume, and sessions in the last 30 days.
- A **12-week training heatmap** showing workout and rest days.
- A **body-weight log** with a trend chart.
- Searchable **exercise history**. Each exercise has an estimated 1-rep max (Epley formula), heaviest weight, most reps, and a progress chart.

### History
- Every logged day, grouped by month.
- Open any past workout to correct numbers, change its date, or delete it.

### Plans
- Ships with a ready-made **8-day split**: Chest/Triceps, Back/Biceps, Legs/Shoulders and Rest, done twice with different exercises.
- **Plan editor.** Add, rename, reorder and delete days and exercises, and mark days as rest days.
- Keep several plans and switch between them. Your history is kept when you switch.
- **Import and export plans as JSON** (format below), and **duplicate** plans.

### Settings and data
- lb / kg units, a rest timer from 0:45 to 4:00, and auto-start of the rest timer.
- **Full backup and restore** as JSON.
- Light and dark mode follow your system setting.
- Respects "reduce motion" and is built for screen readers and large touch targets.

---

## Getting started

### Use it online
Once GitHub Pages is enabled, open:

```
https://grkr9133.github.io/lift-cycle/
```

### Run it locally
No install is needed. Open the file directly:

```bash
git clone https://github.com/grkr9133/lift-cycle.git
cd lift-cycle
open index.html          # macOS. Or double-click the file.
```

Or serve it on your local network so you can open it on your phone:

```bash
python3 -m http.server 8000
# then visit http://<your-computer-ip>:8000 on your phone
```

### Add it to your phone's Home Screen
In Safari, open the page, tap **Share**, then tap **Add to Home Screen**. It then opens full-screen like a native app.

---

## Where your data is stored

| Where it runs | Storage |
|---|---|
| A normal browser (GitHub Pages, local file) | `localStorage` in that browser, under the key `liftcycle.v1`. Data stays on that one device. |
| Inside Claude, signed in | Your Claude account's storage, synced between devices |

Nothing is sent to any third-party server. To move data between devices or browsers, use **Plans → Copy full backup** and then **Restore from backup** on the other device.

> Clearing your browser's site data erases a local-only log. Take a backup now and then.

---

## Plan JSON format

Use this format to paste a plan on the **Plans** tab:

```json
{
  "name": "My new plan",
  "days": [
    {
      "name": "Push",
      "exercises": [
        {
          "name": "Bench Press",
          "group": "Chest",
          "sets": "3",
          "reps": "6–8",
          "notes": "To failure",
          "video": "https://youtu.be/…"
        }
      ]
    },
    { "name": "Rest", "rest": true, "exercises": [] }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Plan name |
| `days[].name` | yes | e.g. "Push", "Legs", "Rest" |
| `days[].rest` | no | `true` makes it a recovery day you mark as done instead of logging sets |
| `exercises[].name` | yes | The stick-figure animation is picked from this name |
| `exercises[].group` | no | Muscle group label |
| `exercises[].sets` / `reps` | no | Free text such as `"2–3"`, `"10 / leg"` or `"Failure"` |
| `exercises[].notes` | no | Technique or intensity cue |
| `exercises[].video` | no | Must be an `https://` link |

You can paste one plan object or an array of plans.

> **Tip:** If you have a plan as a PDF or screenshot, ask an AI assistant to "convert this plan to Lift Cycle JSON in this format" and paste the result.

---

## How it's built

| Area | Approach |
|---|---|
| Stack | Vanilla HTML, CSS and JavaScript in one file. No libraries, bundler or build. |
| Rendering | Template-string views re-rendered from a single state object. One delegated event listener handles clicks, input and changes. |
| Routing | URL hash tabs: `#today`, `#progress`, `#history`, `#plans` |
| Storage | A small backend interface with two implementations: `localStorage`, or a synced document database when run inside Claude. Writes are debounced and retried. |
| Charts | Hand-drawn responsive SVG line charts, redrawn with a `ResizeObserver` |
| Animations | A forward-kinematics stick-figure renderer. Each movement is two poses defined by joint angles, eased between them, and only animated while visible (`IntersectionObserver`). |
| Strength maths | Estimated 1RM = `weight × (1 + reps / 30)` (Epley) |
| Rest timer audio | Web Audio API beep, plus the Vibration API where supported |
| Typography | Barlow and Barlow Condensed (Google Fonts) |

### Project structure

```
lift-cycle/
├── index.html   # the entire app: markup, styles and script
└── README.md
```

---

## Browser support

Works in current versions of Safari (iOS and macOS), Chrome, Edge and Firefox. The styles use modern CSS such as `light-dark()`, so very old browsers may not display correctly.

---

## Disclaimer

Lift Cycle is a personal training log, not medical or coaching advice. Demo video links point to public YouTube content that is not affiliated with this project. Train safely and talk to a professional if you are unsure about an exercise.
