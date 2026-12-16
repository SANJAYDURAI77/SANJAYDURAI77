<img src="./assets/last-train.svg" width="100%" alt="Sanjay D · AI and machine learning · Frontend development. Byte watches the last train cross a mountain lake at sunset.">

<p align="center">
  <a href="#user-content-selected-projects"><strong>Projects</strong></a> &nbsp; · &nbsp;
  <a href="#user-content-play-route-77"><strong>Play Route 77</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/sanjay-d-702427395/">LinkedIn</a>
</p>

I'm **Sanjay D**, a B.Tech student in AI and machine learning. I build web apps with React and TypeScript and experiment with games in Unity. My current project is **JARVIS**, a personal assistant for controlling devices by voice.

## Selected projects

<img src="./assets/leaf.svg" width="26" height="26" align="center" alt=""> **[AI Farming Assistant](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT)** &nbsp; `React` `Express` `Gemini`

Farmers can upload a leaf photo to check for signs of disease. The interface supports English, Tamil and Malayalam.

<details>
<summary>Follow a leaf photo through the app</summary>

The [upload screen](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT/blob/main/views/DiseaseDetect.tsx) previews the photo before sending it to the [Express server](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT/blob/main/server.js). The server asks Gemini for a structured response so the app can show symptoms, treatment suggestions and prevention tips separately.

</details>

<img src="./assets/models.svg" width="26" height="26" align="center" alt=""> **[Wholesale customer classification](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/rand.py)** &nbsp; `Python` `scikit-learn`

Can spending on six product categories distinguish retailers from hotels, restaurants and cafés? I compared eight classifiers on the UCI Wholesale Customers dataset.

<details>
<summary>Five models tied on accuracy. What separated them?</summary>

On my test split, five models scored **93.18% accuracy**. K-nearest neighbors had the highest ROC AUC of the eight at **0.949**. ROC AUC measures how well a model ranks customers from the two groups across different decision thresholds.

[Compare the results](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/results_summary.csv) · [See the ROC curves](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/fig5_roc.png) · [Try the idea in Route 77](#user-content-play-route-77)

</details>

<img src="./assets/chat.svg" width="26" height="26" align="center" alt=""> **[JAR Chatbot](https://github.com/SANJAYDURAI77/JARCHATBOT)** &nbsp; `TypeScript` `Vite` `LM Studio`

A chat interface for a language model running on my laptop. It sends the conversation history with each question so the model can follow up.

<details>
<summary>What happens if the local model is offline?</summary>

The [chat component](https://github.com/SANJAYDURAI77/JARCHATBOT/blob/main/src/components/ChatInterface.tsx) tells the user to start LM Studio and load a model. The [Vite proxy](https://github.com/SANJAYDURAI77/JARCHATBOT/blob/main/vite.config.ts) routes chat requests to the local server on port 1234 during development.

</details>

<details>
<summary><strong>More builds</strong> · Campus tools, Smart Life and my portfolio</summary>

- [Semester GPA simulator](https://github.com/SANJAYDURAI77/REG_STD_PORTAL/blob/main/components/CGPACalculator.tsx) lets students change grades and credits to see how their semester average shifts.
- [Faculty dashboard](https://github.com/SANJAYDURAI77/HICET_MON_PORTAL/blob/main/components/TeacherDashboard.tsx) puts a teacher's schedule and assigned students in one view.
- [Smart Life](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/components/AIChefAssistant.tsx) turns a list of ingredients into a recipe.
- [Portfolio source](https://github.com/SANJAYDURAI77/PORTFOLIO-WEBSITE) includes a draggable [before-and-after slider](https://github.com/SANJAYDURAI77/PORTFOLIO-WEBSITE/blob/main/src/components/BeforeAfterSlider.tsx).

</details>

## Play Route 77

Byte needs to catch the last train. The **three closest signals** on the grid each get one vote. Mint diamonds vote for the mint train and amber triangles vote for the amber train. **Pick a train to see if Byte makes it.**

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
