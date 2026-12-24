# Day 3: Remember every answer

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day3.png)

> How: open Day 3 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day3.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- One JSON line per answer
- synchronized: two calls never mix
- At work: the same 3 methods over JDBC

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-java-backend-l3` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-java-backend-l3.git` (first time only), then `%cd cbc-internship-java-backend-l3` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p app day-03` (it is fine if it is already there).
3. Make the file `app/Store.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== app/Store.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `app/Store.java`. Colab: start a new cell with the line `%%writefile app/Store.java`, paste the script under it and run the cell.
4. Make the file `day-03/UseStore.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-03/UseStore.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-03/UseStore.java`. Colab: start a new cell with the line `%%writefile day-03/UseStore.java`, paste the script under it and run the cell.
5. Make the file `day-03/run.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-03/run.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-03/run.py`. Colab: start a new cell with the line `%%writefile day-03/run.py`, paste the script under it and run the cell.
6. Open data/test/answers.jsonl and read one line.
7. Run it from the repo folder: `python day-03/run.py`. Colab: `!python day-03/run.py`.
8. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day3.png`.
9. Open your Level 3 repo in GitHub Codespaces or VS Code and pull the latest files (`git pull`).
10. Make app/Store.java, day-03/UseStore.java, day-03/run.py, then run: `python day-03/run.py`
11. Finish `day-03/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day3.png` and add the line `![output](output_day3.png)`.
12. Save it on GitHub: `git add .` then `git commit -m "Day 3: Remember every answer"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
13. Open https://github.com/<your-username>/cbc-internship-java-backend-l3/tree/main/day-03 and check your files are there. Copy that address, paste it in the Day 3 box below and press Send. Day 4 opens at once.
14. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-java-backend-l3` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Save every answer of your practice shop.

## Run
```
python day-03/run.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
