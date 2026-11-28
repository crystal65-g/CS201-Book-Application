# CS 201 Book Application System
**Course:** CS 201 – Fall 2026, Illinois Institute of Technology  
**Instructor:** Gerald Balekaki  
**Author:** Ganbolor Gansukh

## Project Description
The **Book Application System** is a console-based Book Application built in Java to keep track of the books I have read. You can log both **Printed Books** and **AudioBooks**, and the program automatically figures out the cost ($0.50 per page for printed books and $0.25 per minute for audiobooks), checks against a $500 reading budget, blocks duplicate entries, and saves everything to a text file so your data isn't lost when you close the app.

### What It Can Do
* **Add Books:** Add printed books or audiobooks with automatic duplicate checking so the same title and author aren't added twice.
* **View Recent Books:** It shows the last 6 books added overall, plus separate views for the last 3 printed books and last 3 audiobooks.
* **Delete & Undo:** Pop the most recently added book to undo a mistake, or delete any book by typing its title.
* **Genre Breakdown:** It counts how many books belong to each genre.
* **Costs, Averages & Budget Alerts:** Calculates total spending, average page counts, average audio length, and warns you if you go over the $500 reading budget.
* **Search & Sort:** Search by title, author, genre, or book type, and sort your list alphabetically by title or from lowest to highest cost.
* **Save & Load:** Export your book list to a `.txt`/`.csv` file and reload it later.

---

### How to Run It

### In IntelliJ IDEA
1. Open the `BookInterface Project` folder in **IntelliJ IDEA**.
2. Make sure `sample TXT Project file.txt` is in the main project folder (right next to `src/`).
3. Open `src/BookApplication.java` and click **Run** on `main()`.
4. Use the numbered menu (`1`–`12`) in the console to test the features.

### From the Terminal
1. Go to the `src` folder:
   ```bash
   cd src
