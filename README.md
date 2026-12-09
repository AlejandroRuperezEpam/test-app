# test-app

A dependency-free, interactive quiz game that runs in Node.js. Choose a category and question count, answer shuffled questions, review your score and explanations, then replay.

## Requirements

- Node.js 18 or later
- npm, included with Node.js

The project uses ES modules and Node.js built-in APIs. It has no external dependencies, so there is no install step.

## Getting started

From the `test-app` directory, start the game with either command:

```sh
npm start
```

or:

```sh
node index.js
```

Follow the prompts to choose a category and question count, then answer each question. At the end, the game shows your score, explains the answers, and reviews incorrect responses. You can choose to replay.

## Categories

- JavaScript Basics
- Node.js Fundamentals
- General Programming

## Features

- Select a quiz category and configure the number of questions.
- Questions are shuffled for each quiz.
- Track progress as you answer.
- See your score and explanations after the quiz.
- Review incorrect answers.
- Replay without restarting the process.

## Available npm scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the quiz game. |
| `npm test` | Invokes Node.js’s built-in test runner. |

## Test status

There are currently no test files in the repository, so no automated tests are available to run. `npm test` invokes the test runner, but it does not run a project test suite.

## Project structure

```text
test-app/
├── data/
│   └── questions.json
├── src/
│   ├── colors.js
│   ├── input.js
│   └── quiz.js
├── index.js
├── package.json
└── .gitignore
```

- **`index.js`** — Loads the question data and starts or replays quizzes.
- **`data/questions.json`** — Contains questions, answer choices, the zero-based index of the correct answer, and an explanation.
- **`src/colors.js`** — Provides ANSI terminal styling.
- **`src/input.js`** — Provides readline prompts and validated selection input.
- **`src/quiz.js`** — Implements quiz flow, question shuffling, scoring, and answer review.
- **`package.json`** — Defines the npm scripts and project configuration.
- **`.gitignore`** — Lists files Git should ignore.
