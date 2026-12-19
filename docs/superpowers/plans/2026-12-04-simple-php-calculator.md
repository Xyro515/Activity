# Simple PHP Calculator Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Simplify the existing PHP arithmetic exercise into beginner-friendly procedural code while preserving its output.

**Architecture:** Keep the program as one procedural PHP script. Store the four arithmetic answers in an associative array, loop over them once, and use basic conditionals for division-by-zero, odd/even, and prime labels.

**Tech Stack:** PHP CLI; no external libraries.

**Spec:** `docs/superpowers/specs/2026-12-04-simple-php-calculator-design.md`

## Global Constraints

- Keep all production code in `php/index.php`.
- Do not introduce functions, classes, frameworks, or dependencies.
- Preserve the output generated for `$num1 = 100` and `$num2 = 100`.
- Division by zero must not emit a PHP warning.

## Review Focus

- A zero divisor should display a clear message instead of triggering a warning.
- Zero should be labeled `Zero` and `Not Prime`.
- Negative integers should be labeled odd/even correctly and `Not Prime`.
- Fractional division results should be labeled `Not an integer` and `Not Prime`.
- Two should be labeled `Even` and `Prime`.

---

### Task 1: Simplify and verify the calculator

**Files:**
- Create: `php/index_test.php`
- Modify: `php/index.php`

**Interfaces:**
- Consumes: PHP CLI and the output produced by including `php/index.php`.
- Produces: The same four formatted result lines currently displayed by `php/index.php`.

- [ ] **Step 1: Add a characterization test**

Create `php/index_test.php` to capture the output of `index.php` and assert the exact addition, subtraction, multiplication, and division lines for the current values. Include assertions covering the expected odd/even and prime labels.

- [ ] **Step 2: Run the test before refactoring**

Run: `php php/index_test.php`

Expected: PASS, establishing the current output as the refactoring baseline.

- [ ] **Step 3: Simplify `php/index.php`**

Keep the associative results array and one `foreach` loop. Use straightforward `if/elseif/else` blocks for the labels, retain the division-by-zero guard, and remove avoidable branching or syntax that does not help a beginner understand the exercise.

- [ ] **Step 4: Run syntax and behavior verification**

Run: `php -l php/index.php`

Expected: `No syntax errors detected in php/index.php`.

Run: `php php/index_test.php`

Expected: PASS with no PHP warnings.

- [ ] **Step 5: Review the final diff**

Run: `git diff --check` and `git diff -- php/index.php php/index_test.php`

Expected: no whitespace errors and only the approved simplification plus its test.
