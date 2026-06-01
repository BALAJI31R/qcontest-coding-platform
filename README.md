# QContest - Coding Contest Platform

A CLI-based coding contest platform where users can create contests, attend them, solve questions of varying difficulty, and compete on a leaderboard.

## Overview

QContest simulates a competitive programming platform. Users register, create questions with difficulty levels, organize contests, and participate to earn scores. The platform tracks contest history and maintains a global leaderboard.

## Tech Stack

- Java
- Gradle 7.4.2
- JUnit 5
- Mockito

## Project Structure

```
app/src/main/java/com/crio/qcontest/
├── App.java                    # Entry point & command registration
├── commands/                   # Command Pattern implementations
│   ├── CommandInvoker.java
│   ├── ICommand.java
│   ├── CreateUserCommand.java
│   ├── CreateQuestionCommand.java
│   ├── CreateContestCommand.java
│   ├── AttendContestCommand.java
│   ├── WithdrawContestCommand.java
│   ├── RunContestCommand.java
│   ├── ContestHistoryCommand.java
│   ├── LeaderBoardCommand.java
│   └── ...
├── entities/                   # Domain models
│   ├── User.java
│   ├── Question.java
│   ├── Contest.java
│   ├── Contestant.java
│   └── DifficultyLevel.java
├── repositories/               # Data access (in-memory)
│   ├── IUserRepository.java
│   ├── IQuestionRepository.java
│   ├── IContestRepository.java
│   └── IContestantRepository.java
└── services/                   # Business logic
    ├── UserService.java
    ├── QuestionService.java
    └── ContestService.java
```

## Supported Commands

| Command | Description |
|---------|-------------|
| `CREATE_USER` | Register a new user |
| `CREATE_QUESTION` | Add a question with difficulty and score |
| `LIST_QUESTIONS` | List questions (optionally filter by difficulty) |
| `CREATE_CONTEST` | Create a contest with selected questions |
| `LIST_CONTEST` | List contests (optionally filter by difficulty) |
| `ATTEND_CONTEST` | Register a user for a contest |
| `WITHDRAW_CONTEST` | Withdraw a user from a contest |
| `RUN_CONTEST` | Execute a contest and calculate scores |
| `CONTEST_HISTORY` | View results of a completed contest |
| `LEADERBOARD` | Display global user rankings |

## Design Patterns

- **Command Pattern** — Each operation is encapsulated as a command object
- **Repository Pattern** — Data access abstracted behind interfaces
- **Service Layer** — Business logic separated from commands and data access

## Build & Run

```bash
# Build the project
./gradlew build

# Run with input file
./gradlew run --args="input=sample_input/sample_input_one.txt"

# Run tests
./gradlew test
```

## Author

Balaji R — Crio.Do
