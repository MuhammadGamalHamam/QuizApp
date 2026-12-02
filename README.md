# QuizApp

> A timed quiz app with score - answer questions, beat the 60-second timer and see your score - built with Flutter and GetX.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![State](https://img.shields.io/badge/State-GetX-8E24AA)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A quiz app with 4 hardcoded questions: a welcome screen, one question at a time with a 60-second timer and a progress bar, instant green/red feedback on each answer, and a score screen at the end (10 points per correct answer).

## Features

- Welcome screen with a name field and a start button
- 4 questions, each with 4 options, shown one per page
- 60-second timer per question with a progress bar (timeout auto-advances)
- Skip button on every question
- Green/red answer feedback with icons after each answer
- Score screen at the end (10 points per correct answer, max 40)

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| State management | `get` 3.24.0 (GetX) |
| Graphics | `websafe_svg` 1.1.4 (background + clock icons) |
| Assets | 2 SVG icons (`bg.svg`, `clock.svg`) |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/QuizApp.git
cd QuizApp
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart                        # GetMaterialApp, dark theme, home: WelcomeScreen
  constants.dart                   # Colors and padding
  controllers/question_controller.dart  # GetX controller: timer, answers, score
  models/Questions.dart            # Question model + 4 hardcoded questions
  screens/welcome/                 # Welcome screen
  screens/quiz/                    # Quiz screen + components (body, question card, option, progress bar)
  screens/score/                   # Score screen
assets/icons/                      # bg.svg, clock.svg
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
