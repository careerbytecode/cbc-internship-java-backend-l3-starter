# Day 4: Never trust input

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day4.png)

> How: open Day 4 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day4.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Check the type, the range and the choices
- Unknown fields are refused
- A clear message beats a crash

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-java-backend-l3` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-java-backend-l3.git` (first time only), then `%cd cbc-internship-java-backend-l3` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p app day-04` (it is fine if it is already there).
3. Make the file `app/Check.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== app/Check.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `app/Check.java`. Colab: start a new cell with the line `%%writefile app/Check.java`, paste the script under it and run the cell.
4. Make the file `day-04/UseCheck.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-04/UseCheck.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-04/UseCheck.java`. Colab: start a new cell with the line `%%writefile day-04/UseCheck.java`, paste the script under it and run the cell.
5. Make the file `day-04/run.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-04/run.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-04/run.py`. Colab: start a new cell with the line `%%writefile day-04/run.py`, paste the script under it and run the cell.
6. Run it from the repo folder: `python day-04/run.py`. Colab: `!python day-04/run.py`.
7. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day4.png`.
8. Open your Level 3 repo in GitHub Codespaces or VS Code and pull the latest files (`git pull`).
9. Make app/Check.java, day-04/UseCheck.java, day-04/run.py, then run: `python day-04/run.py`
10. Add a 7th bad input of your own to UseCheck.
11. Finish `day-04/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day4.png` and add the line `![output](output_day4.png)`.
12. Save it on GitHub: `git add .` then `git commit -m "Day 4: Never trust input"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
13. Open https://github.com/<your-username>/cbc-internship-java-backend-l3/tree/main/day-04 and check your files are there. Copy that address, paste it in the Day 4 box below and press Send. Day 5 opens at once.
14. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-java-backend-l3` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Catch 6 kinds of bad input before the core sees them.

## Run
```
python day-04/run.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
