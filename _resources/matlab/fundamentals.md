---
layout: single
sidebar:
  nav: matlab_sidebar
title: "Fundamentals" 
toc: true
toc_sticky: true
---

## Access MATLAB

**MATLAB** is a licensed software developed by MathWorks, which means access typically requires a paid license.

### For CSU Students

If you are a student at Colorado State University, you likely already have access through the university.

Follow the official CSU installation and access instructions here:
👉 [https://www.engr.colostate.edu/ets/matlab/](https://www.engr.colostate.edu/ets/matlab/)

### General Access

If you are not affiliated with an institution that provides MATLAB, you will need to purchase a license or use a trial through [MathWorks](https://www.mathworks.com/help/install/ug/install-products-with-internet-connection.html).

---

## Matlab Interface 

Similar to [RStudio](https://codingsupport.colostate.edu/r/), MATLAB has a very user friendly interface. 

### Console

Matlab's console is an area where you can run single commands on multiple lines. While you will not be able to make reproducible scripts here, it is still beneficial for working with data in isolation, creating and modifying files, and creating visualizations. 

!["console"]({{site.baseurl}}/matlab/images/Matlab_Console.png?raw=true)

### Files

Matlabs file space is where you can see files that are in your current project, this allows you to easily open, modify, and close files without needing to find them in your system directory 

!["files"]({{site.baseurl}}/matlab/images/Files.png?raw=true)

### Workspace

In your workspace, you can find all the variables you have created within a project. While this is good for knowing what you want to call, it's important to ensure that you do not unassign or reassign variables without clearly stating that in a script or project. 

!["workspace"]({{site.baseurl}}/matlab/images/Workspace.png?raw=true)

### Editor

The matlab editor is where you are able to open script files, markdown documents and others to modify the existing code for reproducibiltiy. When running these files, they will also show up in your environment. 

!["Editor"]({{site.baseurl}}/matlab/images/editor.png?raw=true)



## Syntax

MATLAB syntax is designed to be simple and readable while also allowing for broad applications. 

* A semicolon `;` at the end of a line **Suppresses Output** in the Command Window
* Comments are written using the `%` symbol

```matlab
%This line is a comment and will not run

disp("This line of code will run")
```

The `disp` function displays text or variable values in the Command Window. Commonly, disp is capable of only showing one object meaning one text of string or one variable. 

## Data Types & Assigning Variables

MATLAB automatically assigns a data type when you create a variable.

### Common Data Types

| Data Type  | Description                             |
| ---------- | --------------------------------------- |
| `char`     | Single characters (e.g., `'a'`)         |
| `string`   | Text strings (e.g., `"hello"`)          |
| `double`   | Default numeric type (floating-point)   |
| `single`   | Single-precision floating-point numbers |
| `int`      | Integer types (e.g., `int8`, `uint32`)  |
| `datetime` | Date and time values                    |
| `array`    | Ordered collections of values           |

When assigning variables, we will use the ```=``` operator. 

```matlab
charac = 'a';           % character
strVal = "Betty";       % string
x = 42;                 % numeric (double by default)
```

### The ans Variable

If you don’t assign a result to a variable, MATLAB stores it in a default variable called `ans`.

```matlab
5 + 8       % ans = 13
ans + 9     % ans = 22
```

## Common Commands

One of the most important commands in Matlab is the ```fopen``` command. This command allows you to create and open new files that you can put data into and run commands with. Commonly, you will need to open your files before you begin working on a project if you have scripts and data that you want to be added to your file. 

There are 4 components of the fopen command. 

* **File Name** - Establishes what you file you want to open, if you don't have a file with that name it is automatically created 
* **Permission** - Specifies what values you are able to put into the MATLAB files
* **Machinefmt** - Determines how values are displayed in the file window 
* **EncdingIn** - Expresses how files are encoded such as the language

Here are some command permission strings in MATLAB

|Permission String| Purpose|
|--|--|
|r| Default Reading|
|w| Write; create, or overwrite|
|a| Appending text| 
|r+| Read and Write |
|w+| Read write and overwrite | 
|a+| Read/write; append | 


### Text Printing Commmands

There are various different text printing commands that you can use in MATLAB


| Command   | Description                                 |
| --------- | ------------------------------------------- |
| `disp`    | Displays text or variables                  |
| `fprintf` | Prints formatted text with variables        |
| `diary`   | Saves Command Window input/output to a file |

Another important MATLAB element is *Placeholders*. These allow us to tell our computer the type of data we are filling into a spot in our command. 

| Placeholder  | Data Type                           |
| --------- | ------------------------------------------- |
| %s    | Strings             |
| %i | Integers       |
| %f   | Floating Point Numbers |
| %\n | Newlines |

There are many other placeholders types that you will familiarize yourself with as you work in MATLAB. These are important when trying to use commands such as our **fprintf** command. 


`fprintf` allows you to print text with predetermined variables as well. It does require some knowledge of MATLAB's file commaands however in some cases.

You can print text strings with or without relying on predetermined files. Here are some examples. 

Environment Printing

```matlab
name = "james";
prompt = "Hello my name is %s \n"; %our placeholder %s is for our string name
fprintf(prompt,name)
```

Printing from a file

```matlab
file = fopen('data.txt', 'w') %here we establish that our opened file is under the name file
; 
x = "James"

fprintf(file, 'Hello! My name is %s\n", x) %in the string we specify that our placeholder is a string (text) type

fclose
```

Understanding how to print strings and run commands within a file context is important when creating reproducible functions and scripts. 

## Operators and Expressions

MATLAB supports arithmetic and comparison operators for calculations and logical evaluation.

### Arithmetic Operators

| Operator   | Description        |
| ---------- | ------------------ |
| `+`        | Addition           |
| `-`        | Subtraction        |
| `*`        | Multiplication     |
| `/`        | Division           |
| `mod(a,b)` | Remainder (modulo) |

> Note: MATLAB uses the `mod()` function for remainders (not `%`).

```matlab
modu = mod(17, 3);  % returns 2
disp(modu)
```

### Comparison Operators

Comparison operators allow us to determine if a relationship between two variable exists or not. This is immportant for cleaning and working with large datasets as well as modeling. There are a few common operators that are used 


| Operator | Description              |
| -------- | ------------------------ |
| `<`      | Less than                |
| `>`      | Greater than             |
| `==`     | Equal to                 |
| `<=`     | Less than or equal to    |
| `>=`     | Greater than or equal to |
| `~=`     | Not equal to             |


When we use comparative operators, our system conducts what is called a **Boolean** test which essentially tells us if the statement is true or false. MATLAB has a binary way of expressing this 

`TRUE = 1` 

`FALSE = 0`

Here is an example 

```matlab
A = 8;
B = 7;
combined = A + B;

bool = combined > 20;  
disp(bool)
```
Because bool is false, our console will return 0 

---

## Conditional Statements

Conditional statements allow you to control program flow based on logical conditions.

### If Statements

```matlab
condition = 10;

if condition < 0
    disp("This is a negative number");
elseif condition < 10
    disp("This is a positive number less than 10");
else
    disp("This is a positive number greater than or equal to 10");
end
```

This statement would return our third option "This is a positive number greater than or equal to 10" 

While this may seem simple, as you progress in your coding journey, you will see that these conditional statements will allow you to 
organize your data and model in significant ways! 

### Switch Statements

`switch` is useful when comparing a variable against multiple specific values.

```matlab
num = 2;

switch num
    case 1
        disp("num is equal to 1");
    case 2
        disp("num is equal to 2");
    case 3
        disp("num is equal to 3");
    otherwise
        disp("This number is greater than 3");
end
```
This statement would return 2. 
---

## Next Steps

Now that you’ve learned the basics of MATLAB syntax, variables, and control flow, the next step is to explore:

* Importing and working with datasets
* Creating visualizations and plots
* Applying MATLAB to real-world engineering and research problems

These skills will help you move from basic scripting to practical data analysis and modeling.
