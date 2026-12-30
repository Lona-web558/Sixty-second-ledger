Here is the `README.md` documentation for Sixty Second Ledger.

# Sixty Second Ledger

**Sixty Second Ledger** is a fast-paced, browser-based accounting quiz game designed to test and improve accounting knowledge through timed multiple-choice questions.

Players have 60 seconds to answer as many questions correctly as possible, earning points and competing against their personal best score.

The application combines an interactive quiz experience with a chalkboard-inspired design.

## Features

- **60-Second Challenge:** Each round lasts one minute.
- **Accounting Questions:** University-level multiple-choice questions covering different accounting and finance topics.
- **Randomized Questions:** Questions are shuffled to provide a varied experience.
- **Randomized Answer Choices:** The order of answer options changes with each question.
- **Instant Feedback:** Correct and incorrect answers are highlighted immediately.
- **Live Score Tracking:** Displays the current score throughout the round.
- **Personal Best:** Tracks the highest score achieved.
- **Automatic New Rounds:** A new round starts automatically after the previous round ends.
- **Copy Question:** Copy the current question and its answer options.
- **Visual Countdown:** Includes a circular countdown clock and progress bar.
- **Responsive Design:** Adapts to smaller screens and mobile devices.

## Topics Covered

The question bank includes the following accounting and finance subjects:

1. Financial Accounting
2. Managerial Accounting
3. Cost Accounting
4. Auditing
5. Taxation
6. Financial Statement Analysis
7. IFRS and US GAAP
8. Corporate Finance

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JavaScript)
- Google Fonts:
  - Permanent Marker
  - Caveat
  - Space Mono
  - Inter

## Getting Started

### 1. Download or Clone the Project

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Alternatively, download the project files.

### 2. Open the Application

Locate the main HTML file and open it using a modern web browser.

No installation, database, or build tools are required.

**Note:** An internet connection is required to load the Google Fonts used by the application.

## How to Play

1. Open Sixty Second Ledger in your browser.
2. The game automatically starts a new round.
3. Read the accounting question displayed on the chalkboard.
4. Select one of the four available answers.
5. Receive immediate feedback.
6. Continue answering questions before the countdown reaches zero.
7. At the end of the round, review your final score and personal best.
8. A new round starts automatically.

## Scoring System

- Each correct answer earns **1 point**.
- Incorrect answers do not earn points.
- Only correctly answered questions contribute to the final score.
- Your highest score is displayed as your personal best.

## Project Structure

```text
Sixty-Second-Ledger/
│
├── index.html       # Main application and quiz logic
└── README.md        # Project documentation
```

## Data Storage

The application uses browser storage through the `window.storage` interface to retrieve and save the personal best score.

The storage key is:

```text
best-score-accounting
```

If the storage interface is unavailable, the game continues to function, but the personal best may not persist between sessions. A standard-browser deployment can use `localStorage` as an alternative.

## Design

The application features a chalkboard-inspired visual theme with:

- Dark green chalkboard background.
- Wooden frame styling.
- Chalk-inspired typography.
- Yellow and coral feedback colours.
- Animated countdown indicators.
- An animated chalkboard eraser transition between rounds.

## Privacy

The game does not require user registration or personal account information.

Questions and answers are handled locally in the browser. The application does not intentionally transmit quiz responses to an external server.

## Author

**Lona Matshingana**

Republic of South Africa

## License

This project is available for personal and educational use. Contact the author for permission regarding commercial redistribution or other licensing arrangements.

---

*Sixty Second Ledger – One minute. One challenge. Sharpen your accounting knowledge.*
