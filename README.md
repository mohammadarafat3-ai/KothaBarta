# Kotha Barta (কথা বার্তা)

A simple, friendly **pre-consultation web app** built for healthcare in Bangladesh. Before a patient walks into the doctor's room, Kotha Barta asks 9 easy questions in English, Bangla, or a mix of both—and turns their answers into a clean, organized summary on the doctor's screen.

> **Important Note:** Kotha Barta **only collects and organizes info**. It does **not** guess diseases, suggest medicines, or replace real doctors.

---

## 1. What's the Problem & How We Fix It

### The Problem
When people visit a clinic or hospital in Bangladesh, they often wait in line for hours and only get a few minutes with the doctor. Under pressure, patients get nervous, forget half their symptoms, or struggle to explain things clearly—especially elderly folks or people who aren't comfortable with complex medical words. Doctors end up spending most of their time just asking basic history questions instead of treating the patient.

### Our Solution
**Kotha Barta** handles the basic Q&A before the consultation even starts:
1. **Easy Patient Chat:** Patients answer 9 simple questions by typing, tapping quick-reply buttons, or speaking into the mic—in **English**, **Bangla**, or **regional Bangla styles** (*Standard, Chattogram, Sylhet, Rajshahi*).
2. **Live Doctor Dashboard:** As the patient answers, the doctor's side fills up in real time with neat sections (*Main Complaint, Duration, Severity, Other Symptoms, Medical History, Current Medicines, Allergies, and Extra Notes*) plus the patient's exact words in quotes.
3. **Red-Flag Alerts:** If a patient mentions something urgent (like *chest pain, trouble breathing, bleeding, fainting*) or rates their pain **8/10 or higher**, it pops up in a red alert box so the doctor sees it first.

### UN SDG Goals
* **SDG 3: Good Health and Well-being (Target 3.8):** Saves intake time so doctors and patients get more out of every visit.
* **SDG 10: Reduced Inequalities:** Lets elderly patients, rural communities, and people of any literacy level explain what's wrong using their own voice and local dialect.

---

## 2. Tech Stack (What We Built It With)

* **Frontend & Styling:** Plain HTML5, CSS3 (custom glassmorphism cards, smooth animations, responsive layout), and Vanilla JavaScript—zero heavy frameworks, so it loads fast even on slow Wi-Fi.
* **Fonts & Bilingual UI:** Google Fonts (`Hind Siliguri` for Bangla, `Inter`, `Syne`, and `Space Mono` for English) with an instant `EN | বাংলা` switcher that also converts numbers into Bangla digits.
* **Voice Input:** Built-in browser **Web Speech API** (`SpeechRecognition` / `webkitSpeechRecognition`) supporting `bn-BD` (Bangla) and `en-US` (English).
* **Symptom & History Sorter:** A transparent, rule-based JavaScript parser (`SY` and `HX` keyword dictionaries) that tags symptoms, checks severity scores ($\ge 8$), and blocks any diagnostic claims.
* **Privacy First:** Everything runs locally in your browser tab—nothing is saved to a server or database.

---

## 3. How to Run & Test the Prototype

### Files in This Repo
```text
├── index.html    # The whole app (HTML, CSS, and JS in one file)
├── hero.jpg      # Background photo for the top hero section (keep next to index.html)
└── README.md     # Project docs & disclosures
```

### Running It Locally
No `npm install`, no build steps, and no API keys needed:
1. Make sure `index.html` and `hero.jpg` are in the same folder.
2. Double-click `index.html` to open it in your browser (**Chrome** or **Edge** work best if you want to test the voice mic), or run it with **VS Code Live Server**.

### Things to Try in the Demo
1. **Switch Languages & Accents:** Click `🌐 EN / বাংলা` in the top bar to flip the whole site between English and Bangla, or pick a regional style (*Standard, Chattogram, Sylhet, Rajshahi*) in the chat header.
2. **Answer the 9 Questions:** Type freely (even mixing Bangla and English), tap the quick-reply chips, or hit the **mic button** to talk.
3. **Watch the Doctor's Screen Update:** See the right panel organize your answers live, flag severe symptoms in red, and keep your original quote underneath.
4. **Copy or Reset:** Hit **Copy summary** (`সারাংশ কপি করুন`) to copy a clean text note for the doctor, or click **New patient** (`নতুন রোগী`) to start fresh.

### Hosting on GitHub Pages
1. Push `index.html`, `hero.jpg`, and `README.md` to your GitHub repo.
2. Go to **Settings → Pages**, pick your main branch and `/ (root)` folder, and hit Save.

---

## 4. AI, API & Library Disclosures

To keep everything transparent for the hackathon judges, here is every external tool, browser API, and AI piece involved:

### External Libraries & Fonts
* **Google Fonts (`fonts.googleapis.com`):** Used only for loading `Hind Siliguri`, `Inter`, `Syne`, and `Space Mono`. We didn't use Bootstrap, Tailwind, or any external JS libraries—all CSS and JavaScript were written from scratch.

### Browser APIs
* **Web Speech API (`window.SpeechRecognition` / `window.webkitSpeechRecognition`):** Powers the optional voice-to-text mic button in `bn-BD` and `en-US`. *Note:* In browsers like Chrome or Edge, voice audio may be processed by the browser vendor's speech servers.
* **Clipboard API (`navigator.clipboard.writeText`):** Powers the one-click **Copy summary** button.

### AI & NLP Disclosure
* **How the Current Prototype Works:** Right now, symptom tagging, history sorting, and red-flag detection inside `index.html` run 100% locally in JavaScript using rule-based keyword matching (`SY` & `HX`) and a 9-step question flow (`STEPS`). **No live external LLM or medical API is called during runtime in this static version.**
* **AI Help During Building:** Most of the UI design, layout decisions, custom CSS styling, and interactive JavaScript logic were crafted humanly by our team, with light generative AI assistance used only for brainstorming, refining regional Bangla phrasing, and polishing documentation—not full AI code generation.
* **Next Step (Real AI Backend):** In our full version, the keyword matcher in `render()` swaps out for a dialect-normalization prompt and a structured-JSON LLM pipeline with strict rules against making medical diagnoses.


## 5. License

This project is licensed under the **MIT License**.

```text
MIT License

Copyright (c) 2026 Kotha Barta Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
