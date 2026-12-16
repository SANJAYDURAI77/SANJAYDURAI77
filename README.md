<img src="./assets/last-train.svg" width="100%" alt="Sanjay D · AI and machine learning · Frontend development. Byte watches the last train cross a mountain lake at sunset.">

<p align="center">
  <a href="#user-content-skill-map"><img src="./assets/nav-skills.svg" width="24%" alt="Skills"></a>
  <a href="#user-content-selected-projects"><img src="./assets/nav-projects.svg" width="24%" alt="Projects"></a>
  <a href="#user-content-play-route-77"><img src="./assets/nav-play.svg" width="24%" alt="Play Route 77"></a>
  <a href="https://www.linkedin.com/in/sanjay-d-702427395/"><img src="./assets/nav-linkedin.svg" width="24%" alt="LinkedIn"></a>
</p>

I'm **Sanjay D**, a B.Tech AI & ML student. I turned the voting rule from one of my Python classifiers into [Route 77](#user-content-play-route-77), a game you can play right here. Now I'm building **JARVIS**, a voice assistant for my devices.

## Skill map

<picture><source media="(max-width: 650px)" srcset="https://raw.githubusercontent.com/SANJAYDURAI77/SANJAYDURAI77/eee2fba5204bee47a6b9a423a24c222496b07bb7/assets/skills-mobile.svg"><img src="https://raw.githubusercontent.com/SANJAYDURAI77/SANJAYDURAI77/eee2fba5204bee47a6b9a423a24c222496b07bb7/assets/skills.svg" width="100%" alt="AI and data — Python, NumPy, pandas and scikit-learn. Frontend — React, TypeScript, JavaScript and CSS. Backend — Node.js, Express, SQL and Supabase. Games and 3D — C++, Unity, Unreal Engine and Blender. Tools — Git, Figma, Vite and LM Studio."></picture>

## Selected projects

<p><a href="https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT"><picture><source media="(max-width: 650px)" srcset="./assets/pass-farm-mobile.svg"><img src="./assets/pass-farm.svg" width="100%" alt="AI Farming Assistant. Check leaf photos for signs of disease. Built with React, Express and Gemini. Open the repository."></picture></a></p>

<p><a href="https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/rand.py"><picture><source media="(max-width: 650px)" srcset="./assets/pass-data-mobile.svg"><img src="./assets/pass-data.svg" width="100%" alt="Wholesale customer classification. I compared eight models on retail and hospitality data using Python, pandas and scikit-learn. Open the code."></picture></a></p>

<p><a href="https://github.com/SANJAYDURAI77/JARCHATBOT"><picture><source media="(max-width: 650px)" srcset="./assets/pass-jar-mobile.svg"><img src="./assets/pass-jar.svg" width="100%" alt="JAR Chatbot. A chat interface for a local language model, built with TypeScript, Vite and LM Studio. Open the repository."></picture></a></p>

<details>
<summary><strong>Behind the projects</strong> · Code, design choices and ML results</summary>

**01 · AI Farming Assistant**  
The [upload screen](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT/blob/main/views/DiseaseDetect.tsx) previews a leaf photo before sending it to the [Express server](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT/blob/main/server.js). The interface supports English, Tamil and Malayalam. Gemini returns structured data so symptoms and prevention tips can appear separately.

**02 · Wholesale customer classification**  
I used spending in six product categories to distinguish retailers from hotels, restaurants and cafés. Five of the eight models tied at **93.18% accuracy** on my test split. K-nearest neighbors had the highest ROC AUC at **0.949**. [Compare the scores](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/results_summary.csv) or [inspect the ROC curves](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/fig5_roc.png).

**03 · JAR Chatbot**  
The [chat component](https://github.com/SANJAYDURAI77/JARCHATBOT/blob/main/src/components/ChatInterface.tsx) sends the conversation history with each question. A [Vite proxy](https://github.com/SANJAYDURAI77/JARCHATBOT/blob/main/vite.config.ts) connects it to LM Studio on my laptop. If the connection fails, the chat explains how to start the local server.

</details>

<details>
<summary><strong>More builds</strong> · Campus tools, Smart Life and my portfolio</summary>

- [Semester GPA simulator](https://github.com/SANJAYDURAI77/REG_STD_PORTAL/blob/main/components/CGPACalculator.tsx) lets students change grades and credits to see how their semester average shifts.
- [Faculty dashboard](https://github.com/SANJAYDURAI77/HICET_MON_PORTAL/blob/main/components/TeacherDashboard.tsx) puts a teacher's schedule and assigned students in one view.
- [Smart Life](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/components/AIChefAssistant.tsx) turns a list of ingredients into a recipe.
- [Portfolio source](https://github.com/SANJAYDURAI77/PORTFOLIO-WEBSITE) includes a draggable [before-and-after slider](https://github.com/SANJAYDURAI77/PORTFOLIO-WEBSITE/blob/main/src/components/BeforeAfterSlider.tsx).

</details>

## Play Route 77

Byte needs to catch the last train. Find the **three closest signals** to the robot. Each diamond votes for mint and each triangle votes for amber. **Which train wins?**

<img src="./assets/route-77.svg" width="100%" alt="Byte is at the origin. Mint diamonds are at (−2, −1), (2, 2), (5, 2) and (−7, −2). Amber triangles are at (1, −1), (−4, 1), (4, −1), (−7, 2), (7, −1) and (−2, 3). Each grid square is one unit.">

<details>
<summary><strong>▲ Board the amber train</strong></summary>

The closest signal is amber. That would win with just one vote. Look at the next two signals, one above Byte on the left and one below on the right, and try again.

</details>

<details>
<summary><strong>◆ Board the mint train</strong></summary>

**Made it!** Two mint diamonds outvote the nearest amber triangle. You just ran a **k-nearest neighbors** classifier by eye, with `k=3`.

<img src="./assets/route-77-answer.svg" width="100%" alt="The three nearest signals are one amber triangle and two mint diamonds. Mint wins 2–1.">

</details>

<details>
<summary><strong>Bonus round</strong> · What changes with seven votes?</summary>

**Amber wins 4–3.** The signals stayed in place. Changing how many neighbors vote changed the prediction. I used [seven neighbors in my Python experiment](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/rand.py).

<img src="./assets/route-77-seven.svg" width="100%" alt="The seven closest signals include four amber triangles and three mint diamonds.">

</details>
