# Simple PHP Calculator Design

## Intent

Make the existing arithmetic exercise easier for a beginner to read while preserving its displayed results.

## Goals

- Keep all code in `php/index.php`.
- Use basic variables, an array, `foreach`, and `if/else` statements.
- Show addition, subtraction, multiplication, and division results.
- Label valid results as odd, even, zero, or non-integer and prime or not prime.
- Handle division by zero without a PHP warning.

## Non-goals

- No functions, classes, form inputs, frameworks, or third-party dependencies.
- No redesign beyond the requested beginner-friendly simplification.

## Approaches

1. Beginner-friendly procedural code: selected because it uses only concepts already present in the exercise.
2. Reusable helper functions: rejected because it adds abstraction that is unnecessary for this activity.

## Constraints

Preserve the existing output for the current values `$num1 = 100` and `$num2 = 100`.

