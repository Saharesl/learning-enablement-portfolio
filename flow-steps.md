# Power Automate design notes

This is a design for a scheduled flow. The [Excel workbook](sprint-mapper.xlsx) demonstrates the same planning rules using formulas.

## Inputs

- The [feature plan](features.csv) has one row per feature ID. Each feature has a planned finish sprint, or a blank if it has yet to be scheduled.
- The [topic dependencies](topics.csv) have one row per required topic–feature pair. A repeated topic ID means that the topic depends on several features. Keep a row with a blank feature ID for any topic still awaiting mapping. The release field records whether the topic belongs to the current release.

## Flow

1. Read the current feature plan and topic dependencies at the start of the run.
2. Group the dependency rows by topic ID. For a topic in a later release, return **Deferred**.
3. For each current-release topic, look up every required feature by its ID. If the topic has no identified feature, a feature ID has no match, or a required finish sprint is missing, return **To confirm**.
4. Once every required feature has a planned sprint, compare the sprint numbers as whole numbers and return the largest.
5. Save one result per topic ID. On a repeat run, update its planned finish only when the value changes. Keep the topic title and release scope in their original source fields.

## Example check

The calendar and rescheduling features are scheduled for sprints 3 and 5. The topic that uses both gets 5. If rescheduling moves to sprint 7, that topic gets 7 and the calendar-only topic keeps 3. Compare the four initial results with the [expected output](expected-output.csv).
