I'd describe it by what the analyst is deciding, not column by column. This is how I'd say it to them:

---

**4_fields: the columns of your template**

Each row on this tab becomes one column in the Excel template your suppliers fill in, in the same order. For each row you answer three questions: what is the column called, what does a good value look like, and what happens when a value isn't good.

A row needs only a **Field name** and a **Data type** to work. Everything else is optional.

| You are deciding | Columns | What it does |
|---|---|---|
| What the supplier reads | Field name, Description | The column header, and the instruction shown under it. |
| What kind of value it is | Data type, Data format | Text, number, date, currency, email, dropdown. |
| Whether it must be there | Required, Unique | A blank or a repeated value sends the row back. |
| Who can touch it | Read-only, Hidden | Locks or hides the column. If it is also Required, you must pre-fill it. |
| Whether they pick from a list | Lookup name, Depends on | The list itself lives on 5_lookups. Values must match exactly. |
| Limits on the value | Field length, Numeric, Date and Field input validation | For example a maximum length, a minimum amount, or a date in the past. |
| Tidying before checking | Data cleaning flags | For example trimming stray spaces. |
| How firm the limits are | Strict? | Ticked, a broken limit sends the row back. Unticked, it only warns. |

Three things to know:

- **The check that counts runs when the supplier submits.** Excel helps with dropdowns and locked columns, but a pasted value skips Excel's rules.
- **Some problems always send a row back:** a missing required value, the wrong type or format, a value not in the list, or a duplicate in a Unique column. Limits only warn unless Strict? is ticked.
- **If it looks like a number but isn't one, set Data type to string.** That keeps the leading zeros on postcodes, phone numbers and employee IDs.

