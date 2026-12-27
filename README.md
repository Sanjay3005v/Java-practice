# Java Practice

A collection of **25** beginner Java decision-making and console assignment programs along with the original **33**-problem prompt sheet (`Java questions.txt`).

## Tech Stack

- **Language:** Java (uses `java.util.Scanner` and standard `java.lang` APIs; no external dependencies)
- **Package:** All `.java` files declare `package Decisions;`

## Repository Contents

- **`Java questions.txt`** — Numbered list of 33 Java practice problems covering area calculation, method overloading, divisibility, conditionals (`if-else`, `switch`), grading/salary/loan/fine logic, and basic loops.

### Java Programs (`package Decisions;`)

| File | Description |
| :--- | :--- |
| `calcy.java` | Menu-driven calculator using `switch` |
| `condaction.java` | Odd/even range classification (`Weird` / `Not Weird`) |
| `dayOfTheWeek.java` | Maps day number (`1`–`7`) to day of the week |
| `dec26.java` | Intentional ambiguous method-overload compile-time error demo (`//CTE`) |
| `dec28.java` | Character type check (alphabet, digit, or special character) |
| `diff30.java` | Difference-from-30 conditional calculation |
| `discount.java` | Tiered price discount calculator |
| `eveod.java` | Even or odd check using `switch` |
| `largestOf2.java` | Largest of 2 numbers |
| `largestOf3.java` | Largest of 3 numbers |
| `largest_of_three.java` | Largest of 3 numbers (alternate implementation) |
| `last_digit.java` | Checks whether a number ends with `0` |
| `leap_year.java` | Leap year check |
| `libraryFine.java` | Late book fine and membership cancellation calculator |
| `loanEligibility.java` | Loan eligibility check based on credit score and income |
| `marks.java` | Five-subject percentage and grade calculator |
| `moneycounter.java` | Currency note breakdown counter |
| `perimterAndArea.java` | Compares rectangle area against perimeter |
| `posnegzero.java` | Positive, negative, or zero check |
| `RootsOfQuad.java` | Roots of a quadratic equation |
| `salary.java` | Gross salary (HRA/DA) and service-years bonus calculator |
| `triangle_angle.java` | Triangle validity check from three angles |
| `uppercase.java` | Uppercase character check |
| `vowconif.java` | Vowel or consonant check using `if-else` |
| `vowcons.java` | Vowel or consonant check using `switch` |

## Compiling and Running

Because every source file declares `package Decisions;`, pass `-d out` to `javac` so the `Decisions/` package directory is generated automatically, then run with the fully qualified class name:

```bash
# Example: compile and run the calculator program
javac -d out calcy.java
java -cp out Decisions.calcy
```

> **Note:** `dec26.java` intentionally demonstrates an ambiguous method-overloading compile-time error (`add(10,20);//CTE`), so compile individual files (or exclude `dec26.java`) rather than compiling `*.java` in a single batch.
