# Time & Attendance System

A Java/MySQL time-and-attendance system that records employee clock-in/clock-out punches, applies shift rules, and calculates hours, absenteeism, and pay-period summaries. Built by a seven-person team over four Agile sprints in CS 310 (Software Engineering) at Jacksonville State University, Fall 2026.

**Stack:** Java · MySQL · JDBC · JUnit · Git/GitHub (feature branches, pull requests, GitHub Projects)

## What it does

- Models employees, badges, departments, shifts, and daily schedules
- Records punches and adjusts them to shift rules (grace periods, rounding, lunch deduction)
- Calculates accrued time, absenteeism, and JSON pay-period reports
- Data-access layer (DAO pattern) over MySQL, created through a central `DAOFactory`
- 96 JUnit tests across the model and DAO layers

## My contributions (Bishek Shrestha)

- **Shift model:** built the `Shift` class, which is constructed from shift-table columns for `ShiftDAO`, and brought it in line with the course style rules
- **PunchDAO:** implemented `find(int id)` and `list()` for reading punch records from MySQL, registered it in `DAOFactory`, and wrote the punch list tests
- **Hours calculation fixes:** fixed rounding, the lunch deduction, and double clock-in handling
- **Documentation:** wrote the Javadoc for the model classes, the DAO classes, and `DailySchedule`
- **Scrum Master** for the final sprint (Sprint Four)

## Project structure

```
src/edu/jsu/mcis/cs310/tas_fa26/        model classes (Employee, Punch, Shift, ...)
src/edu/jsu/mcis/cs310/tas_fa26/dao/    data-access layer (PunchDAO, ShiftDAO, ...)
test/edu/jsu/mcis/cs310/tas_fa26/       JUnit tests
```

## Running it

The tests need the course's MySQL database. `DAOProperties` reads the connection settings. With the database in place, run the JUnit tests from your IDE.

---

Forked from the team repository [jsnellen/cs310-002-teamproject-fa26](https://github.com/jsnellen/cs310-002-teamproject-fa26).
