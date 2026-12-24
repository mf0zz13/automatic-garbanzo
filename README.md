# MSSA C# Assignments

> **Status:** Early-learning archive from Microsoft Software and Systems Academy coursework. This is a collection of independent exercises rather than one application, and it is not maintained as a polished portfolio project.

The repository records C# practice across user interfaces, input handling, collections, data structures, algorithms, serialization, and LINQ. Most projects target .NET 8; some use Windows Forms or reference `System.Windows.Forms` and therefore target `net8.0-windows`.

## Exercise index

| Area | Contents |
| --- | --- |
| [Week 4](Assignments/Week_4/) | Windows Forms account-creation and login prototype with an in-memory teacher-account dictionary |
| [Week 5](Assignments/Week_5/) | Small console projects covering input validation, exceptions, strings, arrays, duplicate checks, and coding exercises |
| [Week 6](Assignments/Week_6/) | Menu-driven practice with a custom linked list and stack, a queue, array transformations, matrices, and dictionary challenges |
| [Week 7](Assignments/Week_7/) | Selection and Shell sorting, string interleaving, vowel reversal, anagram checking, a binary search tree, and a parking-space exercise |
| [Week 10](Assignments/Week_10/) | Binary/XML/JSON serialization practice, LINQ filtering, and two algorithm challenges |
| [Week 11](Assignments/Week_11/) | Array-ordering and character-frequency challenge attempts |

Nested READMEs preserve several original prompts and pseudocode notes. Each `.csproj` is intended to be opened or run independently; there is no repository-level solution that combines every week.

## Running an individual project

Install the .NET 8 SDK and use the project path for the exercise you want to inspect. For example, on Windows:

```powershell
dotnet run --project "Assignments/Week_7/Week_7.csproj"
```

Some exercises require Windows. The repository also has no consolidated automated test suite, so the presence of an exercise does not establish current correctness for every input.

## Known issues

These were found by running or tracing the code. The source has been left as submitted.

| Exercise | Issue |
| --- | --- |
| Week 5, flowerbed (`5_3/Part_1`) | Reads past the end of the array for inputs such as `00100`. The prompt asks for commas, but entering them stops the program. |
| Week 6, linked list | Removing the first house also removes the last one. |
| Week 6, stack | The full check is off by one, so pushing one item too many raises an index error instead of showing "Stack is full". |
| Week 7, selection sort (`AssignmentSevenOne`) | Swaps inside the inner loop, so some inputs come out unsorted. For example, `2, 1, 3` stays as it is. |
| Week 7, parking lot (`AssignmentSevenFour`) | Parking a small car uses up a medium space. |
| Week 10, serialization (`10_1`) | Uses `SoapFormatter`, which .NET 8 does not include, and file paths from one specific computer. It does not build as committed. |
| Week 10, merge arrays (`Challenge Two`) | When the first array has no values of its own, the result is lost. |
| Week 11, color sort (`Part_One`) | The sample prints `0 1 1 0 2 2` instead of `0 0 1 1 2 2`. |

## Context

These files show progression through training assignments and retain the structure, prompts, and rough edges of the original work. They are best used as a learning-history reference. Course prompts and scaffolding may be present alongside the authored solutions.
