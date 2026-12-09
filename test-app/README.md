# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts. Choose a category, answer multiple-choice questions, and review your score and any incorrect answers.

## Features

- Three quiz categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Choose all available questions or a smaller set of three or five when the category has enough questions.
- Randomized question order, answer feedback, explanations, a progress bar, and a final score summary.
- Review incorrect answers at the end of each quiz.
- Play multiple rounds in one session.
- Uses Node.js built-in modules only; there are no third-party runtime dependencies.

## Requirements

- Node.js 18 or later.
- A terminal that supports interactive input. ANSI color output is used in the terminal.

## Setup

Clone the repository and enter the application directory:

```sh
git clone https://github.com/AlejandroRuperezEpam/test-app.git
cd test-app/test-app
```

The `package.json` declares no external dependencies, so there is no package installation step. Check that Node.js is available:

```sh
node --version
```

## Run

Start the quiz from the `test-app` directory:

```sh
npm start
```

You can also run the entry point directly:

```sh
node index.js
```

Use the numbered menus to select a category, then the question count. Enter the number next to an answer; the program checks input and asks again if it is out of range. Press Enter when prompted to proceed. At the end, review your score and missed answers, then choose whether to play again.

## Questions and configuration

Quiz data is stored in [`data/questions.json`](data/questions.json). The application reads this file at startup and uses each category's `name` and `questions` list. Each question contains:

- `question`: the prompt shown to the player.
- `options`: the displayed answer choices.
- `answer`: the zero-based index of the correct option.
- `explanation` (optional): text displayed after answering.

To add a category, add an entry under `categories` with a display name and questions in this format. Keep `answer` within the options array and use zero-based indexing. Question order is shuffled when a quiz is created. Available count choices are based on the category's question total: three- and five-question options are shown only when enough questions exist.

Colors and text styles are implemented with ANSI escape codes in `src/colors.js`; there is no color configuration option documented in the code.

## Tests

Run the project's Node.js test command from `test-app`:

```sh
npm test
```

The package script invokes `node --test`. No test files are listed in the repository content, so the available test coverage is not specified.

## Project layout

```text
test-app/
├── data/
│   └── questions.json  # Quiz categories and question content
├── src/
│   ├── colors.js       # ANSI terminal formatting
│   ├── input.js        # Interactive prompts and menu selection
│   └── quiz.js         # Quiz state, scoring, and results
├── index.js            # Application entry point and main loop
└── package.json        # Scripts, package metadata, and Node.js version requirement
```

The repository also contains macOS metadata files under `__MACOSX/`; they are not required to run the application.

## Development notes

`package.json` sets the package to ES module mode (`"type": "module"`) and requires Node.js `>=18.0.0`. Available scripts are `npm start` and `npm test`. The project declares an MIT license. No separate contribution, deployment, or release instructions are present in the repository content.
