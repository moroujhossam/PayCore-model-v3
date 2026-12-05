# PayCore Payroll Management System

A Java payroll management system with a JavaFX desktop interface. The interface uses the existing payroll classes and business rules in the project.

## Features

- Role-based sign-in for Manager and Employee accounts.
- Manager screens for departments, job positions, employees, work records, payroll, financial reports, and tax summaries.
- Employee screens for their own profile, work records, and payslips.
- Payroll calculations and validation handled by the existing `PayrollManager`, `Payroll`, `Bonus`, and `TaxCalculator` classes.
- Local text-file persistence in the `data/` directory.

## Project layout

- `src/main/java/org/example/` — existing payroll domain classes, business logic, and console entry point (`Main`).
- `src/main/java/org/example/ui/` — JavaFX application and UI controllers.
- `src/main/resources/auth/` — login FXML.
- `src/main/resources/manager/` — dashboard FXML.
- `src/main/resources/css/` — application styles.
- `data/` — local runtime data files. This directory is intentionally excluded from Git.

## Requirements

- IntelliJ IDEA
- JDK compatible with the installed JavaFX SDK
- JavaFX SDK with `javafx.controls` and `javafx.fxml`

This project currently uses IntelliJ project configuration rather than Maven or Gradle. Each team member needs a local JavaFX SDK installation.

## Run in IntelliJ IDEA

1. Open the project folder in IntelliJ IDEA.
2. Configure the JavaFX SDK library for the project if IntelliJ reports that JavaFX is missing.
3. Open the `PayCore JavaFX UI` run configuration and set its VM options to the JavaFX SDK `lib` directory on your computer:

   ```text
   --module-path "PATH_TO_YOUR_JAVAFX_SDK/lib" --add-modules javafx.controls,javafx.fxml
   ```

4. Run `org.example.Main` once to create the initial local sample data if `data/` has no employees.
5. Run `PayCore JavaFX UI` to open the graphical application.

The run configuration in this repository was created on one Windows computer, so its JavaFX path must be changed on other computers.

## Local data and sample accounts

`Main` creates initial sample departments, positions, employee accounts, work records, and payrolls when the local data store is empty. The JavaFX application reads and updates that same local `data/` directory. Each team member gets a separate local data store; runtime data is not shared through Git.

Use the sample credentials defined in `src/main/java/org/example/Main.java` for local testing. The sample data includes an inactive employee account that cannot sign in.
