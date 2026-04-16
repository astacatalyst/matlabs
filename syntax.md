# MATLAB Syntax Guide

## Clearing Commands

### `clc` - Clear Command Window
The **`clc`** keyword is used to clear the command window. This removes all text and output displayed in the command window, giving you a clean workspace display.

```matlab
clc;
```

**Purpose:** 
- Clears the command window screen
- Makes the console view clean and uncluttered
- Does not affect stored variables or workspace data

### `clearvars` - Clear Workspace Variables
The **`clearvars`** command is used to clear variables from the workspace. This removes stored variable values and frees up memory.

```matlab
clearvars;
```

**Purpose:**
- Removes all variables from the workspace
- Clears memory allocated to variables
- Resets the variable storage area

#### Clearing Specific Variables
You can also clear specific variables by name:

```matlab
clearvars variable_name1 variable_name2;
```

---

## Summary

| Command | Purpose | Affects |
|---------|---------|---------|
| `clc` | Clear Command Window | Command window display only |
| `clearvars` | Clear Workspace Variables | Variable storage and memory |

Both commands are commonly used together at the start of scripts to ensure a clean working environment:

```matlab
clc;           % Clear command window
clearvars;     % Clear all variables
```
