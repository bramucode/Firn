# Firn Programming Language (v1.0)

**Firn** is a statically-typed, interpreted programming language focused on simplicity, clarity, and ease of use. Firn source files use the **`.firn`** extension.

---

## Table of Contents
1. [Quick Start & Execution](#1-quick-start--execution)
2. [VS Code Setup (Recommended)](#2-vs-code-setup-recommended)
3. [Comments](#3-comments)
4. [Variables, Data Types & Constants](#4-variables-data-types--constants)
5. [Console Input & Output (`Cn`)](#5-console-input--output-cn)
6. [Operators & Math Methods](#6-operators--math-methods)
7. [Random Numbers (`Rnd`)](#7-random-numbers-rnd)
8. [Strings & Escape Sequences](#8-strings--escape-sequences)
9. [Dynamic Arrays](#9-dynamic-arrays)
10. [Control Flow & Scoping](#10-control-flow--scoping)
11. [Functions & Recursion](#11-functions--recursion)
12. [Complete Example](#12-complete-example)

---

## 1. Quick Start & Execution

Download **`Firn-SDK-v1.0.zip`** from the [Releases](https://github.com) section, extract the `firn` folder, and add its path to your Windows **PATH** environment variable.

Create a file with the `.firn` extension (e.g., `hello.firn`) and write your first statement:

```firn
Cn.Out.Nl("Hello, world!");
To run a .firn file from the terminal:Bashfirn hello.firn
Note: If executed without arguments, the interpreter automatically looks for a file named programma.firn in the current directory.2. VS Code Setup (Recommended)For the best development experience in Visual Studio Code, install the Code Runner extension (by Jun Han) to run .firn files with a single click using the Play (▶) button.Install Code Runner from the VS Code Extensions Marketplace.Open your VS Code settings.json (Ctrl + Shift + P → Preferences: Open User Settings (JSON)) and add:JSON"code-runner.executorMapByFileExtension": {
    ".firn": "firn"
},
"code-runner.runInTerminal": true,
"code-runner.saveFileBeforeRun": true
Note: Enabling runInTerminal ensures interactive input via Cn.In() works properly.3. CommentsFirn supports both single-line and multi-line comments:Snippet di codice// Single-line comment

/* 
   Multi-line comment:
   everything inside this block is ignored by the interpreter.
*/
int age = 15;
4. Variables, Data Types & ConstantsEvery statement in Firn ends with a semicolon ;. The language strictly enforces variable types upon declaration and assignment.Primitive TypesTypeDescriptionExampleintInteger numbersint score = 100;floatFloating-point numbers (auto-converts int)float height = 1.75;str / stringText sequences enclosed in double quotesstr name = "Firn";charSingle character (length 1)char initial = "F";boolBoolean values (true or false)bool active = true;arrayDynamic list of elementsarray list = [];Constants (const)To declare a value that cannot be modified during execution, use the const modifier before the type:Snippet di codiceconst float PI = 3.14;
const int MAX_LIVES = 3;
5. Console Input & Output (Cn)The Cn module handles standard terminal interaction:Cn.Out(value); — Prints a value without a trailing newline.Cn.Out.Nl(value); — Prints a value followed by a newline (New Line).Cn.In(); — Reads user input from the keyboard and automatically parses it into the most appropriate type (int, float, bool, or str).Snippet di codiceCn.Out("Enter your name: ");
str user = Cn.In();
Cn.Out.Nl("Welcome, " + user + "!");
6. Operators & Math MethodsArithmetic OperatorsBasic: +, -, *, /Modulo (remainder): %Compound assignment: =, +=, -=, *=, /=, %=Increment and decrement: ++, --Numeric Methodsnumber.sqr(); — Computes the square root and updates the variable in place.number.power(exponent); — Raises the variable to the given exponent and updates it in place.Snippet di codiceint n = 4;
n.power(2); // n becomes 16
n.sqr();    // n returns to 4
Comparison & Logical OperatorsComparison: == (equal), != (not equal), > (greater than), < (less than), >= (greater than or equal), <= (less than or equal)Logical: && (AND), || (OR), ! (NOT)7. Random Numbers (Rnd)The Rnd module generates random values within a [min, max] range:Rnd.Int(min, max) — Returns a random int between min and max (inclusive).Rnd.Float(min, max) — Returns a random float between min and max.Snippet di codiceint dice = Rnd.Int(1, 6);
float chance = Rnd.Float(0.0, 1.0);
8. Strings & Escape SequencesSupported Escape SequencesInside double-quoted strings "", you can use the following special escape characters:\n — New Line\t — Horizontal Tab\r — Carriage Return\" — Literal double quote\\ — Literal backslashSnippet di codiceCn.Out("Line 1\n\tIndented Line 2\nQuote: \"Firn v1.0\"\n");
String Methods & ConversionsConcatenation (+): Joins two strings or a string with any other data type..len() — Returns an int representing the number of characters in the string..toChars() — Converts a string into an array of single characters (char)..toStr() — Converts an array of single characters (char) back into a str.Snippet di codicestr word = "Firn";
int length = word.len();          // 4

array letters = word.toChars();   // ["F", "i", "r", "n"]
letters[0] = "f";
str result = letters.toStr();     // "firn"
9. Dynamic ArraysArrays in Firn are dynamic and can grow or shrink at runtime:Snippet di codicearray numbers = [];         // Creates an empty array
numbers.add(10);            // Appends 10 to the end
numbers.add(20);            // Appends 20 to the end
numbers[0] = 99;            // Updates the element at index 0
numbers.destroy(20);        // Removes the element with value 20

int total = numbers.len();  // Returns the number of elements in the array
10. Control Flow & ScopingFirn uses lexical block scoping: any variable declared inside { ... } exists exclusively within that block and is destroyed when the closing brace is reached.Conditionals (if / else)Snippet di codiceint score = 85;
if (score >= 60) {
    Cn.Out.Nl("Exam passed!");
} else {
    Cn.Out.Nl("Try again.");
}
while LoopSnippet di codiceint counter = 3;
while (counter > 0) {
    Cn.Out.Nl(counter);
    counter--;
}
for LoopThe counter variable declared in the for header is scoped locally to the loop:Snippet di codicefor (int i = 0; i < 5; i++) {
    Cn.Out.Nl("Iteration: " + i);
}
11. Functions & RecursionFunctions are declared by specifying a return type (int, float, str, bool, char, array, or void if nothing is returned). They support multiple parameters, isolated local scopes, and recursion.Snippet di codicevoid greet(str name) {
    Cn.Out.Nl("Hello " + name + "!");
}

int factorial(int n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

greet("Developer");
Cn.Out.Nl("5! = " + factorial(5));
12. Complete ExampleSnippet di codice/* 
   Mini-game: Guess the Secret Number
   Demonstrates constants, Rnd, Cn.In, loops, and conditionals.
*/
const int MIN = 1;
const int MAX = 10;
int secret = Rnd.Int(MIN, MAX);
int attempts = 0;
bool won = false;

Cn.Out.Nl("Guess the number between " + MIN + " and " + MAX + "!\n");

while (!won) {
    Cn.Out("Enter a number: ");
    int guess = Cn.In();
    attempts++;

    if (guess == secret) {
        Cn.Out.Nl("\nCongratulations! You guessed it in " + attempts + " attempts.");
        won = true;
    } else {
        if (guess < secret) {
            Cn.Out.Nl("Too low!");
        } else {
            Cn.Out.Nl("Too high!");
        }
    }
}

You can also install the official VS Code extension (firn-language-1.0.0.vsix) for syntax highlighting, file icons, and a one-click Run button.
