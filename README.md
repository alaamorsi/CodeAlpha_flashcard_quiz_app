# Flashcard Quiz

Create your own multiple-choice quizzes and test yourself. Quizzes are saved on the device, so the app works offline and needs no account. Built with Flutter during my internship at CodeAlpha.

<p>
  <img src="docs/screenshots/home.png" width="240" alt="Home screen with buttons to take or create a quiz">
  <img src="docs/screenshots/question.png" width="240" alt="A quiz question with three answers">
</p>

## Features

- Create a quiz with 3 to 10 questions, each with one correct and two incorrect answers
- Answers are shuffled each time you take a quiz
- See right away whether you were correct, with the right answer highlighted
- Get your score at the end
- Keep all your quizzes and take them again whenever you like

## Built with

| Area | Tools |
| :-- | :-- |
| App | Flutter, Dart |
| State management | Bloc / Cubit |
| Local storage | Hive |

## Project structure

```
lib/
├── core/               # Colors, helper functions and shared widgets
└── features/
    ├── models/         # Question model
    ├── view_models/    # Cubit and states
    └── views/          # Create, take and score quizzes
```

## Run it locally

You need a Flutter version that includes Dart 3.5.3 or later. No other setup is required.

```bash
git clone https://github.com/alaamorsi/CodeAlpha_flashcard_quiz_app.git
cd CodeAlpha_flashcard_quiz_app
flutter pub get
flutter run
```

## Author

**Alaa Morsy Fathy**, Flutter Developer · [GitHub](https://github.com/alaamorsi) · [LinkedIn](https://www.linkedin.com/in/alaa-morsy-fathy)
