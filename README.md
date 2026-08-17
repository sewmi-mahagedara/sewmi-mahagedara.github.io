# sewmi-mahagedara.github.io

My personal portfolio. Live at **https://sewmi-mahagedara.github.io**

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site — HTML, CSS and JavaScript in one file |
| `SewmiMahagedaraCV.pdf` | The CV the "Download CV" buttons link to |

## How to edit it

Everything is in `index.html`. You don't need to install anything — edit it right in GitHub:

1. Open the file on github.com
2. Click the pencil icon (top right)
3. Make your change
4. Scroll down, click **Commit changes**
5. Wait about a minute and refresh the live site

### Where things live

Search `index.html` for these markers:

| To change | Search for |
|---|---|
| Headline and intro | `<header class="hero">` |
| The four stat boxes | `class="metrics"` |
| About paragraphs | `id="about"` |
| Jobs | `id="experience"` |
| Skill tags | `id="skills"` |
| Degrees and certs | `id="education"` |
| Project cards | `id="projects"` |
| Publications | `id="writing"` |
| Contact form | `id="contact"` |

### Adding a job

Copy an existing `<div class="job">` block, paste it where you want it in the
timeline, and change the text. The order on the page is the order in the file —
newest at the top.

### Adding a skill tag

Inside any `<div class="tags">`, add:

```html
<span class="tag">Your new skill</span>
```

### Replacing the CV

Upload a new PDF named exactly `SewmiMahagedaraCV.pdf` and it replaces the old one. The
download buttons don't need changing.

### Changing the colours

Near the top of the `<style>` block:

```css
:root{
  --ac:#A78BFA;   /* purple  */
  --ac2:#F472B6;  /* pink    */
  --ac3:#38BDF8;  /* blue    */
}
```

Change those three hex codes and the whole site re-themes.

## The contact form

Messages go to two places at once:

- **Email** via Web3Forms — the key is in the `access_key` hidden input
- **Phone push** via [ntfy.sh](https://ntfy.sh) — the topic is in `NTFY_TOPIC`
  at the bottom of the file. Subscribe to that topic in the ntfy app to get
  notifications.

Neither service exposes the destination email in the page source.

## Notes

- GitHub Pages takes 30–60 seconds to rebuild after a commit. Hard-refresh
  (Ctrl+Shift+R / Cmd+Shift+R) if you don't see your change.
- This repo is public — anything committed here is visible to anyone. Don't put
  phone numbers, addresses or documents you wouldn't want indexed by Google.
