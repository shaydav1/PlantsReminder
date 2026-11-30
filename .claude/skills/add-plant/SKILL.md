---
name: add-plant
description: Add a new houseplant to PLANTS_CONFIG in plants_reminder.py and document it in docs/configuration.md. Use when the user wants to start tracking a new plant, add a plant to the watering reminders, or says "add <plant>".
argument-hint: "[Hebrew plant name] [summer days] [winter days] [care note]"
---

# Add a plant

Adds one entry to `PLANTS_CONFIG` in `plants_reminder.py` and one matching row to the plant table in `docs/configuration.md`. This skill changes data only. It does not touch scheduling logic.

## 1. Collect the inputs

Arguments come from `$ARGUMENTS`. Parse what is there, then ask for anything missing. Ask for all missing fields in one question.

| Field | Required | Rules |
| :--- | :--- | :--- |
| Name (key) | yes | Hebrew. The key is also the ID that matches watering history (`🪴 השקיה: <name>`), so use the same spelling every time. If the user gives only an English or Latin name, ask for the Hebrew name. Optionally include the Latin name in parentheses, as existing keys do, e.g. `פוטוס זהוב`. |
| `summer_days` | yes | Positive integer. Used May–October. |
| `winter_days` | yes | Positive integer. Used November–April. Normally larger than `summer_days`. If it is not, ask the user to confirm. |
| `note` | yes | Care tip in Hebrew, one short sentence, as in the existing entries. If the user wrote it in English, translate it to Hebrew and show the Hebrew text for approval. |

Do not invent intervals or care notes silently. If the user did not give them, ask. You may suggest typical values, but the user must confirm them.

## 2. Check for duplicates

Read `plants_reminder.py` and check that the key is not already in `PLANTS_CONFIG`. If it is, stop and tell the user. Do not overwrite the existing entry, because changing it could affect that plant's history.

## 3. Edit `plants_reminder.py`

Append the new entry at the end of the `PLANTS_CONFIG` dict, after the last entry. Match the existing format exactly:

```python
    "שם הצמח": {
        "summer_days": 10,
        "winter_days": 20,
        "note": "הערה בעברית",
    },
```

- Use 4-space indentation and a trailing comma.
- If the note contains a double quote (`"`), wrap the note in single quotes instead, as the existing `פוטוס זהוב` entry does. Never leave an unescaped quote inside a double-quoted string.
- Do not change any existing entry, the comments, the settings, or the functions.

## 4. Update `docs/configuration.md`

Add one row to the plant table, after the last row. Use this format:

```markdown
| Hebrew name (Latin name) | N days | N days | Short English care focus |
```

The table is in English apart from the plant names. Write the care focus in English. Keep the table's column alignment.

Do not edit `docs/how-it-works.md` or `readme.md` unless the change actually affects them. Adding a plant changes neither.

## 5. Verify

Run both checks:

```bash
python -m py_compile plants_reminder.py
python -X utf8 -c "import ast; src=open('plants_reminder.py', encoding='utf-8').read(); t=ast.parse(src); print([k.value for n in t.body if isinstance(n, ast.Assign) and any(getattr(x,'id',None)=='PLANTS_CONFIG' for x in n.targets) for k in n.value.keys])"
```

The first command confirms the file still compiles. The second prints the list of plant keys and should include the new one. Google API packages are not needed for either check.

If a check fails, fix the file and run the checks again. Do not finish with a failing check.

## 6. Report back

Tell the user:

- The entry that was added (name, summer and winter intervals, note).
- Both files that changed.
- The check results.
- A reminder that a new plant has no watering history, so its first reminder is due today plus the interval for the current season (summer or winter, based on today's date). The next run creates it, provided the plant has no open reminder yet. Scheduling is unchanged.

Do not commit or push. The project rule is that commits happen only when the user asks.
