# QuizMaster: US Presidents Quiz

<!-- Replace everything in [square brackets] with your own details, then delete these comments. -->

A 10-question quiz about US presidents, built with HTML, CSS and JavaScript. It is my Learning People Project 1 (Online Quiz).

**Live site:** [paste your GitHub Pages link here]
**Repository:** [paste your GitHub repo link here]

![QuizMaster shown on a desktop, tablet and phone](assets/images/screenshots/responsive-mockup.png)
<!-- Optional: one image showing the site on different screen sizes. -->

---

## Contents

1. [Purpose](#purpose)
2. [Features](#features)
4. [Design](#design)
5. [Technologies used](#technologies-used)
6. [Project structure](#project-structure)
7. [Testing](#testing)
8. [Bugs and fixes](#bugs-and-fixes)
9. [Version control](#version-control)
10. [Deployment](#deployment)
11. [Running it locally](#running-it-locally)
12. [Credits and attribution](#credits-and-attribution)
13. [Future improvements](#future-improvements)

---

## Purpose

[Say in 2 to 3 sentences what the site is for. For example: QuizMaster lets people test their knowledge of US presidents. Each round gives 10 questions in a random order and ends with a score and an explanation for every answer.]


## Features

For each feature, add a screenshot, say what it does, and say why it helps the user. Screenshots go in `assets/images/screenshots/`.


### How to play page

![How to play page](assets/images/screenshots/how-to-page.png)

- **What it does:** [Explains how to start, move between questions and how scoring works.]
- **Value to the user:** [New users know what to expect before they begin.]


### Different question types

![A fill-in-the-blank question](assets/images/screenshots/fill-in-question.png)

- **What it does:** [Uses multiple choice, true/false and fill-in-the-blank questions.]
- **Value to the user:** [Variety keeps the quiz interesting and tests recall as well as recognition.]

### Responsive design

CSS media queries change the layout at [600px and 900px]. On small screens the header stacks and buttons go full width. [Add screenshots or notes for phone, tablet and desktop]

### Results and explanations

![Results page](assets/images/screenshots/results-page.png)

- **What it does:** [Shows the score out of 10 and a percentage, then lists each question with the user's answer, the correct answer and an explanation.]
- **Value to the user:** [They learn from their mistakes and can retry with a new set of questions.]

## Accessibility

- Skip link to jump to the main content
- Questions grouped with `fieldset` and `legend`, and every input has a label
- Visible keyboard focus on all interactive elements
- Right and wrong answers are shown in words, not only colour
- Focus moves to each new question and to the results heading
- `lang="en"` set on every page
- [Add any other steps you took, such as `alt` text if you added images.]



## Technologies used

- HTML5
- CSS3 (custom properties, flexbox, media queries)
- JavaScript (ES6)
- Git and GitHub for version control
- GitHub Pages for hosting
- [Add any tools you used: VS Code, browser developer tools, validators.]

## Project structure

```
quizmaster/
├── index.html
├── how-to.html
├── quiz.html
├── README.md
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── quiz.js
    └── images/
        └── screenshots/
```

All file names are lowercase with no spaces, so they work on every operating system.

## Testing

### Validation

| Tool | File | Result | Notes |
|---|---|---|---|
| [W3C HTML Validator](https://validator.w3.org/) | `index.html` | [Pass / issues found] | [fill in] |
| W3C HTML Validator | `how-to.html` | [ ] | [ ] |
| W3C HTML Validator | `quiz.html` | [ ] | [ ] |
| [W3C CSS Validator (Jigsaw)](https://jigsaw.w3.org/css-validator/) | `styles.css` | [ ] | [ ] |
| [JSHint](https://jshint.com/) | `quiz.js` | [ ] | [ ] |

Screenshots of each validator result: [add to `assets/images/screenshots/`]

### Errors and warnings found

Record every one, even small ones, and how you fixed it.

| # | Tool | File | Message | What I did to fix it |
|---|---|---|---|---|
| 1 | [ ] | [ ] | [ ] | [ ] |
| 2 | [ ] | [ ] | [ ] | [ ] |





## Deployment

The site is hosted on GitHub Pages.

1. Push your final code to your GitHub repository.
2. Open the repository on GitHub and go to **Settings**.
3. Select **Pages** in the left menu.
4. Under **Build and deployment**, set the source to **Deploy from a branch**.
5. Choose your branch (`main` or `master`) and the `/ (root)` folder, then select **Save**.
6. Wait a minute or two and refresh the page. The live link appears at the top.
7. Open the link and test the site, checking that it matches the version on your computer.

## Running it locally

1. Clone the repository: `git clone [your repo URL]`
2. Open the folder in your editor.
3. Open `index.html` in a browser. No build step or installation is needed.


## Future improvements

- [A larger question bank, so each round draws 10 from 30 or more]
- [A timer or a high-score list]
- [Difficulty levels]
- [Anything else you would add]
