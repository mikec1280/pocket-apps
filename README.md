# Pocket apps

Small single-purpose phone web apps, hosted on GitHub Pages.

| App | Folder | What it does |
|---|---|---|
| Parking Lot | `parking-lot/` | Park ideas in numbered stalls, then pick one to build this week. |
| Dayline | `dayline/` | A daily one-line puzzle: drag through every dot without crossing. |
| Mash-up | `mash-up/` | Deals two random things and gives you 60 seconds to invent something that combines them. Save the good ones. |
| Two-minute reset | `two-minute-reset/` | Two minutes of slow breathing (in 4, out 6) while you drag your finger through rice paper like raking sand. Counts your resets. |
| Today's one thing | `one-thing/` | Each morning, set the one thing that would make today a win. At night, tap done or not today. Each day is a little paper house; wins light its window, and the streak counts lit windows in a row. |
| Mood Weather | `mood-weather/` | Once a day, log your mood as a weather (sunny, partly cloudy, rainy, stormy, foggy, rainbow) with an optional one-line note. The month shows as a watercolour forecast calendar with a little outlook summary. |
| Doodle Dice | `doodle-dice/` | Roll two dice for a drawing prompt ("a penguin" + "on a unicycle"), then doodle it in wax-crayon style with your finger in 90 seconds. Keep the good ones in your doodle book. |
| Focus Sprout | `focus-sprout/` | Pick 15, 25 or 45 minutes. A watercolor seed grows into a plant while you stay on the page; leave for more than 10 seconds and it wilts. Finished plants go into your garden. |
| Gratitude Jar | `gratitude-jar/` | Once a day, write one good thing and drop it into a painted jar as a marble (colour = month). Tap the jar to shake out a random old note. |
| Landfall | `landfall/` | Explorers land and build a city through seven ages. Two modes, each with its own city: Gentle hands (builds while open; knocks, shakes and drops bring trouble by force, via the motion sensor) and Bitcoin (builds when the live price rises, trouble when it falls; Kraken public API). Six selectable Lemo-Opuscar styles. |
| Porch Lights | `porch-lights/` | A dusk street where each house is someone you care about (weekly, monthly or now and then). Its porch light dims the longer since you reached out; dim houses lean and gather leaves. Tap to text them and the light comes back on. A fully lit street gets fireflies. Silhouette Rhythm style. |

Each app is one self-contained `index.html` with a manifest, icons and a small service worker so it can be added to a phone's home screen and works offline. Everything a person saves stays in their own browser (localStorage); there is no server and no accounts.
