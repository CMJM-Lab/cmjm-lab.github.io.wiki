# Add Yourself to the Lab Website

Follow these steps to add your profile to the [People page](https://cmjm-lab.github.io/people/). It takes about 10 minutes. 🙂

**You need:** a [GitHub account](https://github.com/signup), [Git](https://git-scm.com/downloads) installed, and a photo of yourself.

---

### 1. Download the website to your computer

Open **Terminal** (Mac) or **Command Prompt** (Windows), then copy-paste this and press Enter:

```bash
git clone https://github.com/CMJM-Lab/cmjm-lab.github.io.git
```

> ⚠️ Don't use "Download ZIP". You won't be able to send your changes back from a ZIP.

### 2. Go into the website folder

```bash
cd cmjm-lab.github.io
```

### 3. Create your own branch

A branch is your own copy of the website, where you can make changes safely. Replace `yourname` with your name:

```bash
git checkout -b add-people-yourname
```

### 4. Create your profile file

1. Open the folder `cmjm-lab.github.io/content/people/` in Finder or File Explorer.
2. Create a new file named after you, **all lowercase with dashes**, ending in `.md`.
   Example: `nancy-arya.md`, `bobby-pehtrus.md`

> 💡 Open it with a plain text editor (VS Code, Notepad, or TextEdit in plain-text mode). Don't use Word.

### 5. Paste this template and fill in your details

```yaml
---
title: "Your Name (中文名)"
role: "Master's Student"
affiliation: "Master's Program in Smart Medicine and Health Informatics, National Taiwan University"
image: "/img/people/yourname.jpg"
intro: "Your Name is a Master's student in the CMJM Lab researching ..."
weight: 10
links:
  - title: "GitHub"
    url: "https://github.com/your-username"
  - title: "LinkedIn"
    url: "https://www.linkedin.com/in/your-username"
  - title: "Email"
    url: "mailto:you@g.ntu.edu.tw"
---
```

Tips:
- **title:** the Chinese name is optional. If you don't have one, remove the `(中文名)` part.
- **role:** e.g. `Master's Student`, `PhD Student`, `Research Assistant`.
- **image:** must match your photo's file name in step 6 exactly.
- **intro:** one or two sentences about your research, written in the third person.
- **links:** delete any you don't need. Keep the `mailto:` in front of your email.
- Keep the `"quotes"`, the `---` lines and the spacing exactly as they are.

### 6. Add your photo

1. Rename your photo to match the `image` line, e.g. `yourname.jpg`.
2. Put it in the folder `cmjm-lab.github.io/static/img/people/`.

A **square** photo works best! 📸

### 7. Save and send your changes

Back in Terminal / Command Prompt, run these **one at a time** (replace `yourname` and `Your Name`):

```bash
git add content/people static/img/people
```
```bash
git commit -m "add: Your Name"
```
```bash
git push -u origin add-people-yourname
```

> If it asks you to log in, use your GitHub account.

### 8. Open a Pull Request

1. Go to <https://github.com/CMJM-Lab/cmjm-lab.github.io>.
2. You'll see a yellow banner with your branch. Click **Compare & pull request**.
3. Click **Create pull request**.
4. On the right side, click **Reviewers** and add **`bobbyphtr`** and **`taiwaness`**.

Done! 🎉 Your profile goes live once a reviewer approves and merges it.

---

**Stuck?** Ask `bobbyphtr` or `taiwaness` for help.