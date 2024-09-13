## Hook Registry

As multiple languages are implemented in LunaJuice, the Windows standard function identification format (`dll!name`) becomes less effective and duplicates become more likely, so we also identify each entry by language.

- **Python:** `py/<user chosen name>`
- **Native:** `nat/<dll>!<function>`

In Python, the user chooses the function name as qualified names aren't always unique in Python, and eval expressions can be cumbersome.