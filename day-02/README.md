# Day 2: The core: one method that answers

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day2.png)

> How: open Day 2 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day2.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Core.predict(x) gives a label, a score and the why
- No web code in the core
- It learns from the shop's orders

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-java-backend-l3` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-java-backend-l3.git` (first time only), then `%cd cbc-internship-java-backend-l3` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p app day-02` (it is fine if it is already there).
3. Make the file `app/Json.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== app/Json.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `app/Json.java`. Colab: start a new cell with the line `%%writefile app/Json.java`, paste the script under it and run the cell.
4. Make the file `app/Core.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== app/Core.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `app/Core.java`. Colab: start a new cell with the line `%%writefile app/Core.java`, paste the script under it and run the cell.
5. Make the file `day-02/UseCore.java`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-02/UseCore.java =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-02/UseCore.java`. Colab: start a new cell with the line `%%writefile day-02/UseCore.java`, paste the script under it and run the cell.
6. Make the file `day-02/run.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-02/run.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-02/run.py`. Colab: start a new cell with the line `%%writefile day-02/run.py`, paste the script under it and run the cell.
7. Run it from the repo folder: `python day-02/run.py`. Colab: `!python day-02/run.py`.
8. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day2.png`.
9. Open your Level 3 repo in GitHub Codespaces or VS Code and pull the latest files (`git pull`).
10. Make app/Json.java, app/Core.java, day-02/UseCore.java, day-02/run.py, then run: `python day-02/run.py`
11. Change one known case in Core.CASES and see run.py catch it, then change it back.
12. Finish `day-02/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day2.png` and add the line `![output](output_day2.png)`.
13. Save it on GitHub: `git add .` then `git commit -m "Day 2: The core: one method that answers"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
14. Open https://github.com/<your-username>/cbc-internship-java-backend-l3/tree/main/day-02 and check your files are there. Copy that address, paste it in the Day 2 box below and press Send. Day 3 opens at once.
15. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-java-backend-l3` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Build the core of the order check for your practice shop.

## Run
```
python day-02/run.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
