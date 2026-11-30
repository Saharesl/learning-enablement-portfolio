# Curriculum sprint mapper

A learning team is planning guides for a fictional community studio-booking service. Developers schedule work by feature. Writers plan around the whole task a customer needs to complete. A customer can reserve a studio as soon as the calendar works, but moving that booking also requires the rescheduling feature. Which sprint should the writer plan around?

| Curriculum topic | Required features and their planned finish | Topic’s planned development finish |
|---|---|---|
| Reserve a studio | Calendar (3) | Sprint 3 |
| Reschedule a booking | Calendar (3), Rescheduling (5) | Sprint 5 |
| Join a waitlist | Calendar (3), Waitlist (unscheduled) | To confirm |
| Export a booking report | Report export (8) | Deferred to a later release |

## The planning decision

I used the latest planned sprint across all the features a learner needs for the task. For the rescheduling guide, Sprint 5 is the point to check whether the writer can walk through the complete task. Publication still depends on verifying the instructions against the working product.

An unscheduled feature needs a conversation with the product team. Marking the waitlist topic **To confirm** keeps that question visible. **Deferred** means the curriculum topic is outside the current release, even if its feature already has a planned sprint.

## Try it

1. Download the [Excel workbook](sprint-mapper.xlsx) and open the **Planner** sheet.
2. Change **Rescheduling** in cell **D14** from **5** to **7**. The planned finish for **Reschedule a booking** moves to Sprint 7. **Reserve a studio** still shows Sprint 3.
3. Enter **6** for **Waitlist** in **E14**. The waitlist topic moves from **To confirm** to Sprint 6.

The workbook and sample files use invented records. The CSVs show the original example, so you can compare them with any changes you try in Excel.

[Feature plan](features.csv) · [Topic dependencies](topics.csv) · [Expected results](expected-output.csv) · [Power Automate design notes](flow-steps.md)

[Back to the portfolio](../README.md)
