# Digital GreenWall — Gamified Eco-Interaction Companion Prototype

**Student Name:** [Mann Paresh Patel]  
**Candidate Registration Number:** [1000428]  
**CRS Name:** Artificial Intelligence  
**Course Name:** Critical and Creative Thinking  
**School Name:** Aspee Nutan Academy]  
**Prototype Links:**  
- **Version 1 (Baseline):** [https://www.figma.com/make/b8wl7TvnqC3Gk2IZuj3Vdq/Digital-GreenWall-App?t=gUZMJMeenFyPXGJ3-20&fullscreen=1]  

---

## 1. Project Overview & Purpose
Digital GreenWall is a student-friendly, non-preachy eco-companion prototype designed for school and college students experiencing busy study schedules, screen fatigue, and low motivation for heavy environmental chores. Rather than lecturing students, it leads with personal benefits (*Eye Reset*, *2-Min Break*), quick daily actions, friendly squad progress, and local-only browser storage (`localStorage`) with no server-side personal data collection.

---

## 2. User Persona & Research
To understand student eco-habits, screen fatigue, and study stress, user personas and empathy maps were built around two target student profiles (*Pooja Shah*, 12th Science, exam-stressed; and *Rajesh Kumar*, 1st-year B.Com, high leisure screen time):
- **Canva User Personas & Empathy Maps:** [https://canva.link/aqicclt91zkwnlx]

---

## 3. Core Features & 5-Tab Navigation
The prototype uses a single in-place 5-tab mobile layout with a Light/Dark green theme toggle:
1. **Home:** Streak tracker, 5-stage Avatar status, Daily Seed Streak check-in, personalized AI mission pick, weekly canopy progress, KPIs, 7-day activity chart, and GreenWall photo mosaic.
2. **Missions:** Tiered eco-challenges (*Seed +15 XP*, *Easy +20 XP*, *Medium +50 XP*, *Hard +200 XP* such as *No Plastic for a Day* and *Recycled Bottle Planter*) and squad tasks.
3. **AR View (AR Growers):** Separate desk plant simulation (**Basil / Marigold / Aloe**) with *Water / Sun / Compost* actions, *Moisture / Light / Nutrients* bars, an *AI Growth Tip*, care log, and *Reset Plant* button—plus a 2-minute eye-rest timer, Compost Lab, and 4-panel storyboard. *(Main Avatar stages—Smart Seed to Real Eco Warrior—advance through XP and eco-tasks rather than AR taps alone.)*
4. **Squad:** Weekly team canopy progress, squad member list, cheer/nudge actions, and a **Supportive (No-Shame) View** option.
5. **Vault:** Avatar stage preview, bases, trims, earned badges, eco-codes, and accessibility/privacy controls.

---

## 4. SCAMPER Ideation Summary
Brainstorming and feature refinement were structured using the SCAMPER framework:
- **Miro SCAMPER Board:** [https://miro.com/app/board/uXjVEAS2uKM=/]

| Letter | Full Form | Description |
| :---: | :--- | :--- |
| **S** | **Substitute** | Digital GreenWall replaces preachy eco-warnings and long proof forms with self-first perk tags (*Eye Reset*, *10-Sec Habit*) and 1-tap photo proof using reusable items students already own. |
| **C** | **Combine** | It merges a 2-minute desk eye-rest break with **AR Growers** plant care (Water, Sun, Compost, and Reset) and links **Daily Seed Streak** check-ins to the GreenWall Grid and progress bars. |
| **A** | **Adapt** | It adapts streak protection into **Exam / Rest-Day Freeze** tokens for heavy study or exam weeks and turns group tasks into a 15-leaf **Weekly Canopy Mission**. |
| **M** | **Modify** *(Magnify / Minify)* | It magnifies Hard Mode rewards (**+200 XP** for logging 4–5 timestamped *No Plastic* swaps) while minifying daily check-ins into a single quick photo or 1-tap action. |
| **P** | **Put to Another Use** | It turns mission proof photos into a personal **GreenWall Grid** memory mosaic and uses light and dark green modes to shift between calm focus and energetic squad/vault views. |
| **E** | **Eliminate** | It removes side-rail clutter, hardcoded in-app personas, purchase pressure, and last-place shaming through a single in-place 5-tab layout and a supportive leaderboard option. |
| **R** | **Reverse** *(or Rearrange)* | It flips the usual eco-app flow by leading with personal benefits (*Eye Reset*, *2-Min Break*) and revealing eco-facts *after* rewards rather than lecturing upfront. |

---

## 5. Rule-Based Local AI Personalization Logic
Personalization runs locally in the browser using transparent priority rules (no external AI server):
- **Inputs:** Student level, focus goal (*Eye Reset*, *Get Outdoors*, *Plastic Swaps*, *Squad Goals*), daily/leisure screen time, time of day, exam/stress toggle, streak/freeze state, and squad progress.
- **Decision Flow:**
  1. *Exam/Stress + Night* → Recommends *Power Off Reset* + *Exam Freeze* reminder.
  2. *High Leisure Screen Time* → Recommends an outdoor break (*Walk & Notice*) + squad nudge.
  3. *High Screen Time / Eye-Reset Goal* → Recommends *Window Spotter* or *2-Min AR Eye-Rest Break*.
  4. *Morning* → Highlights *Daily Seed Streak*.
  5. *Default* → Suggests *No Plastic for a Day* or *Squad Weekly Canopy* tasks.
- **Output:** Updates the featured *Home* recommendation, shows a short *"Why This Mission?"* rationale, and reveals a brief eco-fact after completion.

---

## 6. Peer Testing & Version 1 → Version 2 Iterations
Two written peer suggestions were gathered via Google Forms / structured feedback:
1. **First Peer Suggestion:** *"Instead of just snapping a photo for the daily plant-watering challenge, let users record a quick 15-second live video clip of watering the plant."*
2. **Second Peer Suggestion:** *"Show a quick 'Why This Mission?' reason right under the suggested task on Home and add a Supportive Leaderboard toggle so users see why a task fits their day and don't feel bad if they fall behind."*

| Area | Version 1 | Version 2 | Reason for Change |
| :--- | :--- | :--- | :--- |
| **Daily Watering Proof** | Photo-only proof snap | Photo (fast default) + optional **15-sec live watering clip** | Strengthens proof of real-world action without forcing slow or privacy-heavy video on every task. |
| **Mission Rationale & Leaderboard** | Basic mission card & standard rank view | **"Why This Mission?"** reason line + **Supportive Leaderboard** toggle | Makes recommendations transparent and reduces comparison anxiety. |
| **Exam & Rest Days** | Standard streak only | **Exam / Rest-Day Freeze** tokens | Protects motivation during heavy study or exam weeks. |
| **AR Desk Plant** | Basic plant view | Separate **AR Growers** plant with *Reset Plant* & care/AI tips | Separates desk plant growth from XP avatar stages and lets users replay care cycles. |

### Ethics, Accessibility & Privacy Notes
- **Privacy:** All state is stored locally in the browser (`localStorage`); no live GPS tracking or external personal data upload is used.
- **Accessibility & Fairness:** Supports light/dark themes, reduced motion/text/contrast options, optional video proof, and supportive team framing.

---

## 7. Screenshots (v1 vs. v2)
<img width="418" height="680" alt="Screenshot 2026-12-23 182541" src="https://github.com/user-attachments/assets/9707aa9d-b0e8-4d89-afc6-4f9edabfde4e" />
<img width="193" height="204" alt="Screenshot 2026-12-23 183508" src="https://github.com/user-attachments/assets/228dd769-471f-4c00-af8e-e9d62bca5a21" />
<img width="403" height="494" alt="Screenshot 2026-12-23 182143" src="https://github.com/user-attachments/assets/8e9db159-5d9a-4ae4-8a71-e134328062e3" />
<img width="419" height="651" alt="Screenshot 2026-12-23 182521" src="https://github.com/user-attachments/assets/2deb8895-8265-48af-bed4-29359bb1d188" />

---

## 8. Research Findings & References
Key takeaways from secondary research: youth environmental engagement benefits from actionable, relatable experiences; gamification and AR work best when they support intrinsic motivation and clear learning without overwhelming cognitive load; and user-centered iteration helps spot friction early.

1. The Nature Conservancy (2016). *Youth Engagement Annual Impact Report (2016)*. https://www.nature.org/media/aboutus/youth-engagement-annual-impact-report-2016.pdf
2. United Nations Environment Programme (UNEP). *Youth, education and environment*. https://www.unep.org/topics/youth-education-and-environment
3. Mabalay, A. A. (2025). *Gamification for Sustainability: A Systematic Review of Applications, Trends, and Opportunities*. *Computers in Human Behavior*, 165, 108529. https://www.sciencedirect.com/science/article/abs/pii/S0747563224003972
4. Chou, Yu-kai. *The Octalysis Framework*. https://yukaichou.com/gamification-examples/octalysis-complete-gamification-framework/
5. Al-Ansi, A. M., Jaboob, M., Garad, A., & Al-Ansi, A. M. (2023). *Analyzing augmented reality (AR) and virtual reality (VR) recent development in education*. *Social Sciences & Humanities Open*, 8(1), 100532. https://www.sciencedirect.com/science/article/pii/S2590291123001377
6. Nielsen Norman Group (NN/g). *User-Centered Design*. https://www.nngroup.com/topic/user-centered-design/
7. Interaction Design Foundation (IxDF). *What is User Centered Design (UCD)?*. https://www.interaction-design.org/literature/topics/user-centered-design
8. Simon, P. D., Zhong, Y., Cruz, I. C. Dela, & Fryer, L. K. (2025). *Scoping Review of Research on Augmented Reality in Environmental Education*. *Journal of Science Education and Technology*, 34(4), 919–935. https://link.springer.com/article/10.1007/s10956-025-10218-z
