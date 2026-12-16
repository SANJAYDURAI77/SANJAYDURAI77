<img src="./assets/studio/profile.svg" width="100%" alt="Sanjay D · Machine learning and frontend engineering">

<p align="center">
  <a href="#user-content-selected-projects"><img src="./assets/studio/nav-projects.svg" width="24%" alt="Projects"></a>
  <a href="#user-content-model-lab"><img src="./assets/studio/nav-lab.svg" width="24%" alt="Model lab"></a>
  <a href="#user-content-skill-map"><img src="./assets/studio/nav-skills.svg" width="24%" alt="Skills"></a>
  <a href="https://www.linkedin.com/in/sanjay-d-702427395/"><img src="./assets/studio/nav-linkedin.svg" width="24%" alt="LinkedIn"></a>
</p>

I'm **Sanjay D**, a B.Tech student in AI and machine learning. I use React and TypeScript to build interfaces for AI tools. My current project is **JARVIS**, a voice assistant for controlling my devices.

## Selected projects

<p><a href="https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT"><picture><source media="(max-width: 650px)" srcset="./assets/studio/farm-compact.svg"><img src="./assets/studio/farm.svg" width="100%" alt="AI Farming Assistant. Check leaf photos for signs of disease. Built with React, Express and Gemini. Open the repository."></picture></a></p>

<p><a href="https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/rand.py"><picture><source media="(max-width: 650px)" srcset="./assets/studio/models-compact.svg"><img src="./assets/studio/models.svg" width="100%" alt="Wholesale customer classification. I compared eight models on retail and hospitality data using Python, pandas and scikit-learn. Open the code."></picture></a></p>

<p><a href="https://github.com/SANJAYDURAI77/JARCHATBOT"><picture><source media="(max-width: 650px)" srcset="./assets/studio/jar-compact.svg"><img src="./assets/studio/jar.svg" width="100%" alt="JAR Chatbot. A chat interface for a local language model, built with TypeScript, Vite and LM Studio. Open the repository."></picture></a></p>

**All repositories** &nbsp; [Recently updated ↗](https://github.com/SANJAYDURAI77?tab=repositories&sort=updated) &nbsp; · &nbsp; [Most starred ↗](https://github.com/SANJAYDURAI77?tab=repositories&sort=stargazers)

<details>
<summary><strong>Code walkthrough</strong> · Photo uploads, model evaluation and local chat</summary>

**01 · AI Farming Assistant**  
The [upload screen](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT/blob/main/views/DiseaseDetect.tsx) previews a leaf photo before sending it to the [Express server](https://github.com/SANJAYDURAI77/AI-FARMING-ASSISTANT/blob/main/server.js). The interface supports English, Tamil and Malayalam. Gemini returns structured data so symptoms and prevention tips can appear separately.

**02 · Customer classification**  
In [the training script](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/rand.py), I held out 20% of the data for testing. For each cross-validation fold, the scaler learned the mean and variance from the training rows alone. [Compare the eight models](#user-content-model-lab).

**03 · JAR Chatbot**  
The [chat component](https://github.com/SANJAYDURAI77/JARCHATBOT/blob/main/src/components/ChatInterface.tsx) sends the conversation history with each question. A [Vite proxy](https://github.com/SANJAYDURAI77/JARCHATBOT/blob/main/vite.config.ts) connects it to LM Studio on my laptop. If the connection fails, the chat explains how to start the local server.

</details>

<details>
<summary><strong>More projects</strong> · Campus tools, Smart Life and my portfolio</summary>

- [Semester GPA simulator](https://github.com/SANJAYDURAI77/REG_STD_PORTAL/blob/main/components/CGPACalculator.tsx) lets students change grades and credits to see how their semester average shifts.
- [Faculty dashboard](https://github.com/SANJAYDURAI77/HICET_MON_PORTAL/blob/main/components/TeacherDashboard.tsx) puts a teacher's schedule and assigned students in one view.
- [Smart Life](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/components/AIChefAssistant.tsx) turns a list of ingredients into a recipe.
- [Portfolio source](https://github.com/SANJAYDURAI77/PORTFOLIO-WEBSITE) includes a draggable [before-and-after slider](https://github.com/SANJAYDURAI77/PORTFOLIO-WEBSITE/blob/main/src/components/BeforeAfterSlider.tsx).

</details>

## Model lab

**Five classifiers tied on test accuracy. How would you break the tie?**

I used spending across six product categories to tell retailers apart from hotels, restaurants and cafés in the UCI Wholesale Customers dataset. Open any two rankings to see which models move up or down.

<details>
<summary><strong>Test accuracy</strong> · How often did each model get the customer type right?</summary>

Five models scored **93.18%** on the same held-out customers. Accuracy alone gave me no way to choose among them.

<img src="./assets/studio/ranking-test.svg" width="100%" alt="Test accuracy, highest first. Decision tree 93.18%, Random forest 93.18%, Gradient boosting 93.18%, AdaBoost 93.18%, K-nearest neighbors 93.18%, Logistic regression 89.77%, SVM (RBF) 89.77%, Naive Bayes 89.77%.">

</details>

<details>
<summary><strong>Cross-validation</strong> · Which model had the best average across five folds?</summary>

The **RBF support vector machine** led with **90.91%** mean accuracy across five folds of the training data. It tied for last on the single test split.

<img src="./assets/studio/ranking-cv.svg" width="100%" alt="Cross-validation, highest first. SVM (RBF) 90.91%, Random forest 90.33%, Logistic regression 90.06%, Naive Bayes 89.78%, AdaBoost 89.50%, K-nearest neighbors 89.48%, Gradient boosting 89.20%, Decision tree 89.20%.">

</details>

<details>
<summary><strong>ROC AUC</strong> · Which model ranked retailers above hospitality customers most often?</summary>

**K-nearest neighbors** led on this test split at **0.9494**, just ahead of the RBF support vector machine at **0.9476**. The gap is small enough that I’d check it on another split before choosing a model.

<img src="./assets/studio/ranking-auc.svg" width="100%" alt="ROC AUC, highest first. K-nearest neighbors 0.9494, SVM (RBF) 0.9476, Random forest 0.9381, Gradient boosting 0.9339, AdaBoost 0.9330, Logistic regression 0.9321, Decision tree 0.9283, Naive Bayes 0.8929.">

</details>

[Training code](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/rand.py) &nbsp; · &nbsp; [Raw scores](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/results_summary.csv) &nbsp; · &nbsp; [ROC curves](https://github.com/SANJAYDURAI77/SMART-LIFE-ROBOTHON-/blob/main/fig5_roc.png)

<a name="play-route-77"></a>
<details>
<summary><strong>Route 77</strong> · Try k-nearest neighbors with 3 votes, then 7</summary>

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

</details>

## Skill map

<picture><source media="(max-width: 650px)" srcset="./assets/studio/skills-compact.svg"><img src="./assets/studio/skills.svg" width="100%" alt="AI and data — Python, NumPy, pandas and scikit-learn. Frontend — React, TypeScript, JavaScript and CSS. Backend — Node.js, Express, SQL and Supabase. Games and 3D — C++, Unity, Unreal Engine and Blender. Tools — Git, Figma, Vite and LM Studio."></picture>
