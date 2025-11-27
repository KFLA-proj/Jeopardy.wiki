# How to Run

## 1. Clone the Repository
Clone the project using Git or open in a supported IDE:

```bash
git clone https://github.com/KFLA-proj/Jeopardy.git
```

## 2. Navigate into project
```bash
cd Jeopardy
# IMPORTANT: navigate into the project folder before running commands
```

Open the project in Visual Studio Code or any Java IDE that supports Maven.

## 3. Build the Project
Open a terminal in the project root and run:

```bash
mvn package
```

This will compile classes and resolve dependencies.

## 4. Prepare Game Files
Place the game question files in the project root (or specify paths when prompted):

- CSV: `sample_game_CSV.csv`  
- JSON: `sample_game_JSON.json`  
- XML: `sample_game_XML.xml`

## 5. Run the Application
You can run from your IDE by navigating to `src/main/java/com/comp3607/runner` and running `JeopardySession.java`, or run from the terminal:

```bash
mvn exec:java -Dexec.mainClass="com.comp3607.runner.JeopardySession"
```

Follow the on-screen prompts to:
- Select the game file (CSV, JSON, or XML)  
- Enter the number of players (1–4)  
- Enter player names  
- Select and answer questions

## 6. View Generated Reports
Reports are generated automatically in the `reports` folder:

- `game_report.txt`  
- `game_event_log.csv`  
- `game_report.docx`  
- `game_report.pdf`

Open the files with a compatible viewer (text editor, spreadsheet software, Word, PDF reader).

## Setup Requirements
- JDK 11+  
- Maven 3.8+  
- Visual Studio Code or any Java IDE (optional)  
- All libraries are managed via Maven dependencies.
