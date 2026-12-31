# Academic Command Centre · MDCAT 2027

My own marks spreadsheet had become messy, so I turned it into a real dashboard. You enter your HSSC marks once, and it shows your strengths, where you're losing points, and what you need to reach your MDCAT goal.

**[Try it live →](https://ahyanakmal.github.io/mdcat-academic-command-centre/)**

![Marks tab](screenshots/1-marks.png)

## What it contains

| Tab | What you get |
|---|---|
| **Marks** | Edit first-year, second-year and practical marks for all 8 subjects. Everything recalculates as you type. |
| **Analysis** | Colored bars for each subject, plus the 3 subjects where you can win back the most points. |
| **Roadmap** | Set a target total and plan the gain per subject. A warning appears if a plan goes over the maximum. |
| **MDCAT** | An aggregate calculator (10% Matric, 40% FSc, 50% MDCAT) that also tells you the MDCAT score you need for your desired aggregate. |
| **Backup** | Copy a backup code, restore it later, or reset everything. |

<p>
<img src="screenshots/2-analysis.png" width="49%" alt="Analysis">
<img src="screenshots/3-roadmap.png" width="49%" alt="Roadmap">
</p>
<p>
<img src="screenshots/4-aggregate.png" width="49%" alt="MDCAT aggregate">
<img src="screenshots/5-backup.png" width="49%" alt="Backup and restore">
</p>

## About the numbers

The marks shown on first load are **example data**, not anyone's actual result. Replace them with your own. Your changes are saved only in your own browser (`localStorage`), so use the Backup tab to move them to another device.

The 2027 weightings are provisional. Please confirm them against the official UHS notice.

## Running it

One file, no build.

```bash
git clone https://github.com/ahyanakmal/mdcat-academic-command-centre
# open index.html
```

## Built with

HTML, CSS, plain JavaScript. A teal, saffron and coral palette, with an animated heartbeat line over a graph-paper grid. Supports light and dark modes and respects reduced-motion settings.

---

Created by **Ahyan Akmal**, from Bahawalpur (Pakistan).
[GitHub](https://github.com/ahyanakmal) · [LinkedIn](https://linkedin.com/in/ahyan-akmal-jaam-19bb4b3a2) · [Portfolio](https://github.com/ahyanakmal/portfolio)

If this was useful to you, a ⭐ on the repository would make me very happy. A bug or an idea? Open an issue, I read all of them.
