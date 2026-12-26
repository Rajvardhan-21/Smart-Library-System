# Smart Library System

**Interactive digital library management application built with Python and Streamlit, powered by custom Object-Oriented Programming and classic Data Structures & Algorithms (BST, search, and sorting).**

> **Live Demo Note:** A previously linked Streamlit Cloud deployment (`https://ary4n7-smart-library-system-app-1ft5bp.streamlit.app/`) is hosted under an external account (`ary4n7`) — please confirm whether it is a collaborator deployment or replace with a `Rajvardhan-21` deployment.

---

## 1. Project Overview

Smart Library System digitizes book cataloging, borrowing/due-date tracking, searching, and sorting through a clean Streamlit web interface backed by in-memory Python data structures implemented from scratch.

## 2. Problem Statement

Manual library registers make searching titles, locating book IDs, sorting catalogs, and tracking issue/due dates slow and error-prone.

## 3. Core Features & Implemented Algorithms (`app.py`)

Unlike typical CRUD tutorials, `app.py` (673 lines) explicitly implements classic CS data structures and algorithms:

| Category | Implemented Symbols | Purpose |
| :--- | :--- | :--- |
| **OOP Models** | `Book`, `BSTNode`, `BookBST` | Catalog metadata, borrow status, issue/due dates, and Binary Search Tree indexing |
| **Search Algorithms** | `linear_search(books, title)`, `binary_search(books, book_id)` | Title lookup vs. $O(\log n)$ sorted Book ID lookup |
| **Sorting Algorithms** | `bubble_sort`, `selection_sort`, `merge_sort` + `merge` | Catalog ordering and algorithmic comparison |
| **UI & Styling** | `render_book_card(book)` + custom HTML/CSS | Visual book cards, status tracking, wide-layout Streamlit interface |

## 4. Technology Stack

- **Language:** Python 3.9+
- **Web Framework:** Streamlit (`streamlit>=1.32.0`)
- **Standard Library:** `datetime`, `textwrap`
- **Styling:** Inline HTML/CSS within Streamlit components

## 5. Installation & Execution

```bash
git clone https://github.com/Rajvardhan-21/Smart-Library-System.git
cd Smart-Library-System
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## 6. Project Structure

```text
Smart-Library-System/
├── app.py              # Complete Streamlit app, OOP models, BST, search & sort algorithms
├── requirements.txt    # Runtime dependency (streamlit)
├── .gitignore
├── LICENSE
├── .github/workflows/ci.yml
└── README.md
```

## 7. Screenshots

*Genuine UI screenshots pending capture from a live Streamlit run.*

## 8. Future Improvements

- Persist book inventory and issue/return history in SQLite instead of in-memory state.
- Add borrower authentication and overdue notification logic.
- Add `pytest` unit tests for `BookBST`, search, and sorting functions.

## 9. Author & License

**Rajvardhan Yadav** · B.Sc. Data Science Student, VSIT Mumbai  
[GitHub](https://github.com/Rajvardhan-21) · [LinkedIn](https://www.linkedin.com/in/rajvardhan-yadav-496926370/) · [Portfolio](https://rajvardhan-phi.vercel.app/)  
Licensed under the [MIT License](./LICENSE).
