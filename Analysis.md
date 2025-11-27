## Major Requirements
- Load game data from CSV, JSON, or XML files provided by the teacher.
- Support 1–4 players playing on a single device in turn-based gameplay.
- Allow players to select a category and question value each turn.
- Present questions, accept answers, evaluate correctness, and update scores.
- Prevent reuse of answered questions and end the game when all questions are answered or a player quits.
- Automatically log all interactions for Process Mining in `game_event_log.csv`.
- Generate structured reports in TXT, CSV, DOCX, and PDF formats, showing turn-by-turn actions, scores, and totals.
- Handle invalid inputs and edge cases gracefully (e.g., invalid question selection, malformed file, or incorrect answer choice).

## Use Cases
1. **Evaluating Valid Gameplay**
   - **Input:** Valid question file loaded; 1–4 players take turns selecting questions and answering correctly or incorrectly.
   - **Output:** Scores updated after each turn; question removed after being answered; events logged; final report generated.

2. **Single Player Correct Answer**
   - **Input:** Player selects a question and answers correctly.
   - **Output:** Player’s score increases by question value; question removed from vault; event logged; reports updated.

3. **Single Player Wrong Answer**
   - **Input:** Player selects a question and answers incorrectly.
   - **Output:** Player’s score remains unchanged; question remains in vault; event logged; reports updated.

4. **Full Game with Multiple Players**
   - **Input:** Multiple players take turns selecting and answering questions until the vault is empty.
   - **Output:** Scores updated after each turn; questions removed once answered; chronological event log maintained; final reports generated.

5. **Invalid Input Handling**
   - **Input:** Player enters an invalid question format, answer choice, or an unavailable file.
   - **Output:** System prompts player to enter valid input; game continues without crashing; errors logged for review.

## Target Users
This Jeopardy Game is designed for students and educators seeking an interactive, turn-based quiz experience. It is suitable for classroom use, practice sessions, or self-study, providing both gameplay feedback and structured reporting for assessment.
