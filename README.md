# Quiz CLI

An interactive command-line quiz game for learning and testing your programming knowledge. Choose a category, answer multiple-choice questions, and review your results and explanations.

## Features

- Multiple quiz categories loaded from JSON data
- Choose to answer all available questions or a shorter quiz
- Shuffled questions, progress indicator, and immediate feedback
- Explanations and review of incorrect answers
- Play again without restarting the application
- Built with Node.js ES modules and no external runtime dependencies

## Requirements

- Node.js 18 or later
- A terminal with interactive input support

## Getting started

The application files are in the `test-app/` directory. From the repository root, run:

```bash
cd test-app
npm start
```

Alternatively, from `test-app/` you can run:

```bash
node index.js
```

Follow the prompts to choose a category, select how many questions to answer, and enter your answers. Use the prompts to continue between questions and choose whether to play another round.

## Project structure

```text
test-app/
├── data/
│   └── questions.json   # Quiz categories, questions, options, and explanations
├── src/
│   ├── colors.js        # Terminal color helpers
│   ├── input.js         # Interactive terminal input helpers
│   └── quiz.js          # Quiz logic and results
├── index.js             # Application entry point
└── package.json
```

## Development

Run the project's test script from `test-app/`:

```bash
npm test
```

Quiz content can be edited in `test-app/data/questions.json`. Each category contains a name and a list of questions with answer options, the correct answer index, and an optional explanation.

## License

MIT
