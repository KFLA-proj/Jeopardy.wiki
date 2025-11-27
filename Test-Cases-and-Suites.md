# Testing Methodology

The testing process for the Jeopardy Game is modular and extensible. Each test verifies specific components of the game, including question loading, player actions, scoring, turn rotation, and report generation. Tests cover normal gameplay and edge cases to ensure robustness and correctness.

Testing includes:
- Checking question loading (CSV, JSON, XML) and graceful handling of invalid/missing files.
- Evaluating player actions and score updates for correct and incorrect answers.
- Verifying gameplay progression (turn rotation, question removal).
- Validating report generation (TXT, CSV, DOCX, PDF) and error handling.

---

## Vault and Question Loading Tests

These tests verify that the Vault can handle valid and invalid inputs.

```java
@Test
public void testVaultLoadInvalidFile() {
    Vault vault = new Vault();
    Reader reader = new CSVReader("nonexistent_file.csv");
    vault.loadQuestions(reader);
    assertTrue("Vault should be empty for invalid file", vault.getAll().isEmpty());
}
```

This test ensures that if an invalid or missing file is loaded, the Vault remains empty and no exceptions are thrown. This prevents the game from crashing due to missing data.

---

## Player Answer Tests

These tests check that the game correctly evaluates player answers and updates scores.

### Single Player — Correct Answer

```java
@Test
public void testSinglePlayerCorrectAnswer() {
    Game game = new Game();
    Player player = new Player("TestPlayer");
    game.getPlayers().add(player);

    Map<Character, String> options = Map.of(
            'A', "Option A",
            'B', "Option B",
            'C', "Option C",
            'D', "Option D");

    Question q = new Question("Category", 10, "Sample?", options, 'A');
    game.getVault().addQuestion(q);

    ActionTaken answerAction = new AnswerQuestionAction(player, q, 'A');
    answerAction.execute(game);

    assertEquals(10, player.getScore());
    assertTrue(game.getVault().getAll().isEmpty());
}
```

Verifies that when a player answers correctly, the score increases by the question's value and the question is removed from the vault.

### Single Player — Wrong Answer

```java
@Test
public void testSinglePlayerWrongAnswer() {
    Game game = new Game();
    Player player = new Player("TestPlayer");
    game.getPlayers().add(player);

    Map<Character, String> options = Map.of(
            'A', "Option A",
            'B', "Option B",
            'C', "Option C",
            'D', "Option D");

    Question q = new Question("Category", 10, "Sample?", options, 'A');
    game.getVault().addQuestion(q);

    ActionTaken answerAction = new AnswerQuestionAction(player, q, 'B');
    answerAction.execute(game);

    assertEquals(0, player.getScore());
    assertTrue(game.getVault().getAll().contains(q));
}
```

Ensures that incorrect answers do not increase the player’s score and that the question remains available for future players.

---

## Full Game Simulation

This test simulates a complete game with multiple players to ensure correct game flow.

```java
@Test
public void testFullGameWith4PlayersRandomAnswers() {
    Game game = new Game();
    Vault vault = game.getVault();
    Reader reader = new CSVReader("sample_game_CSV.csv");
    vault.loadQuestions(reader);
    assertTrue("Vault should have questions loaded", vault.getAll().size() > 0);

    Player p1 = new Player("Alice");
    Player p2 = new Player("Bob");
    Player p3 = new Player("Charlie");
    Player p4 = new Player("Diana");
    game.getPlayers().addAll(List.of(p1, p2, p3, p4));

    GameLogger logger = new GameLogger("GAME001");
    game.attach(logger);

    Random random = new Random();
    int currentPlayerIndex = 0;

    while (!vault.getAll().isEmpty()) {
        Player currentPlayer = game.getPlayers().get(currentPlayerIndex);
        Question selectedQuestion = vault.getAll().get(0);

        ActionTaken selectAction = new SelectQuestionAction(currentPlayer, selectedQuestion);
        selectAction.execute(game);

        char answer = (char) ('A' + random.nextInt(4));
        ActionTaken answerAction = new AnswerQuestionAction(currentPlayer, selectedQuestion, answer);
        answerAction.execute(game);

        vault.removeQuestion(selectedQuestion);

        currentPlayerIndex = (currentPlayerIndex + 1) % game.getPlayers().size();
    }

    assertTrue("Vault should be empty at end of game", vault.getAll().isEmpty());
    assertTrue("At least one player should have points",
            p1.getScore() > 0 || p2.getScore() > 0 || p3.getScore() > 0 || p4.getScore() > 0);
}
```

Tests the game loop with 4 players and random answers, ensuring the game completes with all questions answered and scores recorded.

---

## Report Generation Tests

These tests ensure that the game logger produces valid output reports in all formats and handles exceptions gracefully.

```java
@Test
public void testReportGenerationExceptionHandling() {
    GameLogger logger = new GameLogger("TEST01");

    try {
        TXTReportGenerator txtReport = new TXTReportGenerator("/invalid_path/report.txt");
        txtReport.generate(logger);
    } catch (Exception e) {
        fail("Report generation should not throw an exception, but got: " + e.getClass().getSimpleName());
    }
}
```

Verifies that report generation handles invalid paths without crashing the program.

---
