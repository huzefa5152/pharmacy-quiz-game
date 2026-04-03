# Pharmacy Tech Quiz App

![Next.js](https://img.shields.io/badge/Next.js-13.4-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

An interactive quiz application designed to test **pharmacy technician** knowledge with multiple-choice questions, instant feedback, score tracking, and confetti celebrations on perfect scores.

---

## Features

- **Multiple-Choice Questions** — Pharmacy technician knowledge questions with 4 answer options
- **Instant Feedback** — Correct/incorrect indicators after each answer
- **Score Tracking** — Real-time score counter throughout the quiz
- **Confetti Celebration** — React Confetti animation on perfect scores
- **Responsive Design** — Tailwind CSS for mobile-friendly layout
- **App Router** — Built with Next.js 13 App Directory structure

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| Next.js 13.4 | React meta-framework (App Router) |
| React 18 | UI components |
| Tailwind CSS 3.3 | Utility-first styling |
| React Confetti | Celebration animations |
| PostCSS | CSS processing |

## Getting Started

### Prerequisites
- Node.js 16+
- npm or yarn

### Setup
```bash
git clone https://github.com/huzefa5152/pharmacy-quiz-game.git
cd pharmacy-quiz-game
npm install
npm run dev
```

Open http://localhost:3000 to play the quiz.

## Project Structure

```
app/
├── layout.js          # Root layout
├── page.js            # Home page
├── globals.css        # Global styles (Tailwind)
├── data.js            # Quiz questions & answers
└── quiz/
    └── page.jsx       # Quiz interface
public/
├── *.svg              # Static assets
```

## License

This project is licensed under the MIT License.
