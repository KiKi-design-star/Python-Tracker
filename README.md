# Python-Tracker
My project about volunteer tracking

"""
Volunteer Hours Tracker — Grades 9–10
Tkinter GUI + SQLite Database

Run in Thonny.
Automatically creates volunteer.db in the working folder.

Concepts:
- Functions
- Variables and input fields
- Buttons and events
- If/else statements
- Loops
- Date validation
- SQLite CRUD
- SQL COUNT and SUM
"""

import sqlite3
import tkinter as tk
from tkinter import ttk, messagebox
from datetime import datetime

DB = "volunteer.db"


# ==========================================
# 1. DATABASE CONNECTION
# ==========================================

def connect():
    conn = sqlite3.connect(DB)

    conn.execute("""
        CREATE TABLE IF NOT EXISTS activities (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            activity TEXT NOT NULL,
            organization TEXT NOT NULL,
            hours REAL NOT NULL,
            date_received TEXT
        )
    """)

    # Check whether date_received exists
    columns = conn.execute(
        "PRAGMA table_info(activities)"
    ).fetchall()

    column_names = [column[1] for column in columns]

    if "date_received" not in column_names:
        conn.execute(
            "ALTER TABLE activities ADD COLUMN date_received TEXT"
        )
        conn.commit()

    return conn


# ==========================================
# 2. ADD SAMPLE DATA
# ==========================================

def seed_data():
    conn = connect()

    count = conn.execute(
        "SELECT COUNT(*) FROM activities"
    ).fetchone()[0]

    if count == 0:
        samples = [
            ('Food sorting', 'Food Bank', 2.5, '2026-01-10'),
            ('Park cleanup', 'Community Centre', 3, '2026-01-15'),
            ('Book shelving', 'Library', 1.5, '2026-01-20'),
            ('Event setup', 'School', 2, '2026-02-01')
        ]

        conn.executemany(
            """
            INSERT INTO activities
            (activity, organization, hours, date_received)
            VALUES (?, ?, ?, ?)
            """,
            samples
        )

        conn.commit()

    conn.close()


# ==========================================
# 3. DATE VALIDATION
# ==========================================

def valid_date(date):
    try:
        datetime.strptime(date, "%Y-%m-%d")
        return True
    except ValueError:
        return False


# ==========================================
# 4. CLEAR INPUT FIELDS
# ==========================================

def clear_fields():
    activity_entry.delete(0, tk.END)
    organization_entry.delete(0, tk.END)
    hours_entry.delete(0, tk.END)
    date_entry.delete(0, tk.END)

    # Remove selected table record
    for item in record_table.selection():
        record_table.selection_remove(item)


# ==========================================
# 5. ADD A VOLUNTEER RECORD
# ==========================================

def add_record():
    activity = activity_entry.get().strip()
    organization = organization_entry.get().strip()
    hours_text = hours_entry.get().strip()
    date_received = date_entry.get().strip()

    if not activity or not organization:
        messagebox.showwarning(
            "Missing Information",
            "Please enter an activity and organization."
        )
        return

    try:
        hours = float(hours_text)

        if hours <= 0:
            messagebox.showwarning(
                "Invalid Hours",
                "Hours must be greater than 0."
            )
            return

    except ValueError:
        messagebox.showwarning(
            "Invalid Hours",
            "Please enter a valid number of hours."
        )
        return

    if not valid_date(date_received):
        messagebox.showwarning(
            "Invalid Date",
            "Enter a valid date using YYYY-MM-DD."
        )
        return

    conn = connect()

    conn.execute(
        """
        INSERT INTO activities
        (activity, organization, hours, date_received)
        VALUES (?, ?, ?, ?)
        """,
        (activity, organization, hours, date_received)
    )

    conn.commit()
    conn.close()

    clear_fields()
    view_records()

    messagebox.showinfo(
        "Success",
        "Volunteer record added successfully!"
    )


# ==========================================
# 6. VIEW ALL RECORDS
# ==========================================

def view_records():
    for item in record_table.get_children():
        record_table.delete(item)

    conn = connect()

    rows = conn.execute(
        """
        SELECT id, activity, organization, hours, date_received
        FROM activities
        ORDER BY date_received
        """
    ).fetchall()

    conn.close()

    for row in rows:
        record_table.insert(
            "",
            tk.END,
            values=(
                row[0],
                row[1],
                row[2],
                f"{row[3]:g}",
                row[4] or "Not entered"
            )
        )

    update_summary()


# ==========================================
# 7. UPDATE A RECORD
# ==========================================

def update_record():
    selected = record_table.selection()

    if not selected:
        messagebox.showwarning(
            "No Selection",
            "Please select a record to update."
        )
        return

    activity = activity_entry.get().strip()
    organization = organization_entry.get().strip()
    hours_text = hours_entry.get().strip()
    date_received = date_entry.get().strip()

    if not activity or not organization:
        messagebox.showwarning(
            "Missing Information",
            "Please enter the activity and organization."
        )
        return

    try:
        hours = float(hours_text)

        if hours <= 0:
            messagebox.showwarning(
                "Invalid Hours",
                "Hours must be greater than 0."
            )
            return

    except ValueError:
        messagebox.showwarning(
            "Invalid Hours",
            "Please enter a valid number."
        )
        return

    if not valid_date(date_received):
        messagebox.showwarning(
            "Invalid Date",
            "Enter a valid date using YYYY-MM-DD."
        )
        return

    record = record_table.item(selected[0])
    record_id = record["values"][0]

    conn = connect()

    result = conn.execute(
        """
        UPDATE activities
        SET activity=?, organization=?, hours=?, date_received=?
        WHERE id=?
        """,
        (activity, organization, hours, date_received, record_id)
    )

    conn.commit()
    conn.close()

    clear_fields()
    view_records()

    if result.rowcount:
        messagebox.showinfo(
            "Success",
            "Volunteer record updated!"
        )
    else:
        messagebox.showwarning(
            "Not Found",
            "Record could not be found."
        )


# ==========================================
# 8. DELETE A RECORD
# ==========================================

def delete_record():
    selected = record_table.selection()

    if not selected:
        messagebox.showwarning(
            "No Selection",
            "Please select a record to delete."
        )
        return

    confirm = messagebox.askyesno(
        "Confirm Delete",
        "Are you sure you want to delete this record?"
    )

    if confirm:
        record = record_table.item(selected[0])
        record_id = record["values"][0]

        conn = connect()

        conn.execute(
            "DELETE FROM activities WHERE id=?",
            (record_id,)
        )

        conn.commit()
        conn.close()

        clear_fields()
        view_records()

        messagebox.showinfo(
            "Deleted",
            "Volunteer record deleted successfully!"
        )


# ==========================================
# 9. CALCULATE SUMMARY
# ==========================================

def update_summary():
    conn = connect()

    count = conn.execute(
        "SELECT COUNT(*) FROM activities"
    ).fetchone()[0]

    total = conn.execute(
        "SELECT COALESCE(SUM(hours), 0) FROM activities"
    ).fetchone()[0]

    conn.close()

    summary_label.config(
        text=f"Total Activities: {count}     "
             f"Total Volunteer Hours: {total:g}"
    )


# ==========================================
# 10. LOAD SELECTED RECORD INTO INPUTS
# ==========================================

def select_record(event):
    selected = record_table.selection()

    if selected:
        record = record_table.item(selected[0])
        values = record["values"]

        clear_input_only()

        activity_entry.insert(0, values[1])
        organization_entry.insert(0, values[2])
        hours_entry.insert(0, values[3])
        date_entry.insert(
            0,
            "" if values[4] == "Not entered" else values[4]
        )


def clear_input_only():
    activity_entry.delete(0, tk.END)
    organization_entry.delete(0, tk.END)
    hours_entry.delete(0, tk.END)
    date_entry.delete(0, tk.END)


# ==========================================
# 11. MAIN WINDOW
# ==========================================

root = tk.Tk()

root.title("Volunteer Hours Tracker")
root.geometry("1000x700")
root.minsize(800, 600)
root.configure(bg="#EAF2F8")


# ==========================================
# 12. APPLICATION TITLE
# ==========================================

title_label = tk.Label(
    root,
    text="VOLUNTEER HOURS TRACKER",
    font=("Arial", 23, "bold"),
    bg="#1F4E79",
    fg="white",
    pady=18
)

title_label.pack(fill=tk.X)


subtitle = tk.Label(
    root,
    text="Record, manage and celebrate your community service!",
    font=("Arial", 12),
    bg="#EAF2F8",
    fg="#333333"
)

subtitle.pack(pady=10)


# ==========================================
# 13. INPUT SECTION
# ==========================================

input_frame = tk.LabelFrame(
    root,
    text="Volunteer Activity Information",
    font=("Arial", 12, "bold"),
    bg="#EAF2F8",
    padx=15,
    pady=15
)

input_frame.pack(fill=tk.X, padx=20, pady=10)


# Activity

tk.Label(
    input_frame,
    text="Activity:",
    font=("Arial", 11),
    bg="#EAF2F8"
).grid(row=0, column=0, padx=8, pady=8, sticky="w")

activity_entry = tk.Entry(
    input_frame,
    font=("Arial", 11),
    width=25
)

activity_entry.grid(row=0, column=1, padx=8, pady=8)


# Organization

tk.Label(
    input_frame,
    text="Organization:",
    font=("Arial", 11),
    bg="#EAF2F8"
).grid(row=0, column=2, padx=8, pady=8, sticky="w")

organization_entry = tk.Entry(
    input_frame,
    font=("Arial", 11),
    width=25
)

organization_entry.grid(row=0, column=3, padx=8, pady=8)


# Hours

tk.Label(
    input_frame,
    text="Hours:",
    font=("Arial", 11),
    bg="#EAF2F8"
).grid(row=1, column=0, padx=8, pady=8, sticky="w")

hours_entry = tk.Entry(
    input_frame,
    font=("Arial", 11),
    width=25
)

hours_entry.grid(row=1, column=1, padx=8, pady=8)


# Date

tk.Label(
    input_frame,
    text="Date (YYYY-MM-DD):",
    font=("Arial", 11),
    bg="#EAF2F8"
).grid(row=1, column=2, padx=8, pady=8, sticky="w")

date_entry = tk.Entry(
    input_frame,
    font=("Arial", 11),
    width=25
)

date_entry.grid(row=1, column=3, padx=8, pady=8)


# ==========================================
# 14. INPUT BUTTONS
# ==========================================

input_button_frame = tk.Frame(
    root,
    bg="#EAF2F8"
)

input_button_frame.pack(pady=8)


tk.Button(
    input_button_frame,
    text="Add Record",
    command=add_record,
    bg="#27AE60",
    fg="white",
    font=("Arial", 10, "bold"),
    width=16
).grid(row=0, column=0, padx=6)


tk.Button(
    input_button_frame,
    text="Update Record",
    command=update_record,
    bg="#2980B9",
    fg="white",
    font=("Arial", 10, "bold"),
    width=16
).grid(row=0, column=1, padx=6)


tk.Button(
    input_button_frame,
    text="Delete Record",
    command=delete_record,
    bg="#C0392B",
    fg="white",
    font=("Arial", 10, "bold"),
    width=16
).grid(row=0, column=2, padx=6)


tk.Button(
    input_button_frame,
    text="Clear Fields",
    command=clear_fields,
    bg="#7F8C8D",
    fg="white",
    font=("Arial", 10, "bold"),
    width=16
).grid(row=0, column=3, padx=6)


# ==========================================
# 15. RECORD TABLE
# ==========================================

table_frame = tk.LabelFrame(
    root,
    text="Volunteer Records",
    font=("Arial", 12, "bold"),
    bg="#EAF2F8",
    padx=10,
    pady=10
)

table_frame.pack(fill=tk.BOTH, expand=True, padx=20, pady=10)


columns = (
    "ID",
    "Activity",
    "Organization",
    "Hours",
    "Date"
)

record_table = ttk.Treeview(
    table_frame,
    columns=columns,
    show="headings",
    height=12
)


record_table.heading("ID", text="ID")
record_table.heading("Activity", text="Activity")
record_table.heading("Organization", text="Organization")
record_table.heading("Hours", text="Hours")
record_table.heading("Date", text="Date Received")


record_table.column("ID", width=50, anchor="center")
record_table.column("Activity", width=200)
record_table.column("Organization", width=200)
record_table.column("Hours", width=100, anchor="center")
record_table.column("Date", width=150, anchor="center")


# Scrollbar

scrollbar = ttk.Scrollbar(
    table_frame,
    orient=tk.VERTICAL,
    command=record_table.yview
)

record_table.configure(
    yscrollcommand=scrollbar.set
)

record_table.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
scrollbar.pack(side=tk.RIGHT, fill=tk.Y)


# When a record is selected, load it into the input fields.

record_table.bind(
    "<<TreeviewSelect>>",
    select_record
)


# ==========================================
# 16. SUMMARY DISPLAY
# ==========================================

summary_label = tk.Label(
    root,
    text="Total Activities: 0     Total Volunteer Hours: 0",
    font=("Arial", 13, "bold"),
    bg="#1F4E79",
    fg="white",
    pady=15
)

summary_label.pack(fill=tk.X, side=tk.BOTTOM)


# ==========================================
# 17. START APPLICATION
# ==========================================

seed_data()
view_records()

root.mainloop()

