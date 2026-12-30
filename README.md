<p align="center">
  <a href="https://github.com/gurucharan-k?tab=repositories"><img src="https://raw.githubusercontent.com/gurucharan-k/gurucharan-k/main/assets/horizon.svg" width="100%" alt="GuruCharan Kondaveti · Computer Science and Engineering at KL University"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gurucharan-cse"><img src="https://raw.githubusercontent.com/gurucharan-k/gurucharan-k/main/assets/linkedin.svg" height="36" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/gurucharan-k?tab=repositories"><img src="https://raw.githubusercontent.com/gurucharan-k/gurucharan-k/main/assets/repos.svg" height="36" alt="Browse all repositories"></a>
  <a href="https://github.com/gurucharan-k/SouChef/releases/tag/kitchen-preview"><img src="https://raw.githubusercontent.com/gurucharan-k/gurucharan-k/main/assets/demo.svg" height="36" alt="Get the SouChef demo"></a>
  <a href="https://gurucharan-k.github.io/Care-Hub/"><img src="https://raw.githubusercontent.com/gurucharan-k/gurucharan-k/main/assets/carehub.svg" height="36" alt="Open the CareHub demo"></a>
</p>

I'm **GuruCharan**, a computer science student at **KL University**. I like building things I can use and then figuring out how they work underneath, from the way a cooking timer keeps time to the way a shell runs a pipeline.

Right now I'm building [**SouChef**](https://github.com/gurucharan-k/SouChef). My favorite part is what happens the second time you make a dish. Open the recipe and the note you left last time is right there, before the first step.

## Selected projects

| Project | What you can explore | Open directly |
| :--- | :--- | :--- |
| [**SouChef**](https://github.com/gurucharan-k/SouChef)<br>React · TypeScript | Scale a recipe, check the pantry and cook one step at a time. | [Walkthrough](https://github.com/gurucharan-k/SouChef#cook-a-dish) · [Download HTML](https://github.com/gurucharan-k/SouChef/releases/download/kitchen-preview/SouChef.html) · [Browser tests](https://github.com/gurucharan-k/SouChef/blob/main/tests/browser.mjs) |
| [**PralayDisha**](https://github.com/gurucharan-k/PralayDisha)<br>JavaScript · Python | A flood mapping prototype that connects satellite imagery to a Leaflet map. | [Map viewer](https://github.com/gurucharan-k/PralayDisha/blob/76ab27c17c21b64a9b82f5f7657539ef6b23134c/frontend/src/components/MapViewer.js) · [FastAPI routes](https://github.com/gurucharan-k/PralayDisha/blob/76ab27c17c21b64a9b82f5f7657539ef6b23134c/backend/main.py) |
| [**ShellForge**](https://github.com/gurucharan-k/shellforge)<br>C | Follow a command from tokens to a running pipeline in a Unix-style shell. | [Lexer](https://github.com/gurucharan-k/shellforge/blob/main/src/lexer.c) · [Parser](https://github.com/gurucharan-k/shellforge/blob/main/src/parser.c) · [Executor](https://github.com/gurucharan-k/shellforge/blob/main/src/executor.c) |
| [**CareHub**](https://github.com/gurucharan-k/Care-Hub)<br>HTML · CSS · JavaScript | A healthcare interface prototype with patient, doctor, pharmacist and admin views. | [Live demo](https://gurucharan-k.github.io/Care-Hub/) · [Patient screen](https://github.com/gurucharan-k/Care-Hub/blob/main/patient-home.html) |
| [**CSV Normalizer & Validator**](https://github.com/gurucharan-k/csv-normaliser-validator)<br>Java | Clean up CSV values and separate accepted rows from rejected ones. | [Normalizer](https://github.com/gurucharan-k/csv-normaliser-validator/blob/main/Normalizer.java) · [Validation rules](https://github.com/gurucharan-k/csv-normaliser-validator/blob/main/Validator.java) |

## Inside SouChef

Select a screen to open the code behind it.

| Check ingredients | Set the timer | Recall a note |
| :---: | :---: | :---: |
| [![The pantry matches garlic and tomatoes](https://raw.githubusercontent.com/gurucharan-k/SouChef/main/docs/images/recipe.jpg)](https://github.com/gurucharan-k/SouChef/blob/6f4e0079ffea8e71f2886cf3dfe7e9582f990dfd/src/components/RecipeModal.tsx#L47-L52) | [![One step with a 25-minute timer](https://raw.githubusercontent.com/gurucharan-k/SouChef/main/docs/images/cooking.jpg)](https://github.com/gurucharan-k/SouChef/blob/6f4e0079ffea8e71f2886cf3dfe7e9582f990dfd/src/components/KitchenTimer.tsx#L3-L18) | [![The last cooking note above the recipe](https://raw.githubusercontent.com/gurucharan-k/SouChef/main/docs/images/last-cooked.jpg)](https://github.com/gurucharan-k/SouChef/blob/6f4e0079ffea8e71f2886cf3dfe7e9582f990dfd/src/App.tsx#L179-L189) |

<details>
<summary><strong>How does a note find its way back to the right recipe?</strong></summary>

Each diary entry has its own ID. When I log a dish from a recipe, the entry also stores that recipe’s ID. Two recipes can have the same name and still keep their notes separate.

[Follow the data flow](https://github.com/gurucharan-k/SouChef/blob/main/docs/how-it-works.md) · [Inspect browser storage](https://github.com/gurucharan-k/SouChef/blob/main/src/hooks/useLocalStorage.ts) · [See the reload test](https://github.com/gurucharan-k/SouChef/blob/6f4e0079ffea8e71f2886cf3dfe7e9582f990dfd/tests/browser.mjs#L177-L199)

</details>

## What I'm learning

I'm working on the jump from browser storage to a database. The next question for SouChef is how two people can cook from the same recipe and each see only the notes they choose to share.

[Connect on LinkedIn](https://www.linkedin.com/in/gurucharan-cse) · [Browse my repositories](https://github.com/gurucharan-k?tab=repositories) · [Suggest a SouChef feature](https://github.com/gurucharan-k/SouChef/issues/new?template=feature_request.md)
