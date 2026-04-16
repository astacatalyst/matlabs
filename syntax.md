# MATLAB Syntax Guide

## Comments

### `%` - Comment Symbol
The **`%`** symbol is used to add comments in MATLAB code. Any text following the `%` symbol on the same line is treated as a comment and is ignored by the MATLAB interpreter.

```matlab
% This is a single-line comment
x = 5;  % This comment explains what x represents
```

**Purpose:**
- Add explanatory text to your code
- Make code more readable and maintainable
- Temporarily disable lines of code during debugging
- Document function purposes and variable meanings

#### Block Comments
For multi-line comments, use multiple `%` symbols:

```matlab
% This is a multi-line comment
% that spans several lines
% and provides detailed explanation
```

#### Best Practices
- Use comments to explain complex logic
- Comment variable declarations with their purpose
- Add comments before function definitions
- Use comments to mark sections of your code

---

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

### `whos` - Show Workspace Variables
The **`whos`** command is used to display all variables that currently exist in the workspace. It shows detailed information about each variable including its name, size, bytes, and class.

```matlab
whos;
```

**Purpose:**
- Displays a list of all variables in the workspace
- Shows variable names, dimensions, and data types
- Helps you keep track of what data is stored
- Shows memory usage for each variable

**Output Example:**
```
  Name      Size            Bytes  Class      Attributes

  a         1x1                 8  double     
  b         2x3                48  double     
  str       1x5                10  char       
```

#### Getting Variables of Specific Type
You can view specific variables with additional details:

```matlab
whos variable_name;        % Show info for specific variable
```

---

## Summary

| Command | Purpose | Affects |
|---------|---------|---------|
| `clc` | Clear Command Window | Command window display only |
| `clearvars` | Clear Workspace Variables | Variable storage and memory |
| `whos` | Show Workspace Variables | Displays variable information (read-only) |

Both commands are commonly used together at the start of scripts to ensure a clean working environment:

```matlab
clc;           % Clear command window
clearvars;     % Clear all variables
```
