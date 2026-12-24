# OCPS 1.3: Advanced Calendar Scheduling

**Status: DRAFT**
**Date: 2025-07-03**

## 1. Introduction

This document defines version 1.3 of the Open Cron Pattern Specification (OCPS). It is a backward-compatible superset of [OCPS 1.2](../specifications/OCPS-1.2.md).

This version introduces powerful modifiers for complex monthly scheduling scenarios, including `L` (last), `#` (nth), and `W` (closest weekday).

-----

## 2. Design Rationale

This iteration introduces syntax to express complex, calendar-based scheduling constraints that are difficult or impossible to define using the baseline syntax. It adopts the `L` (last), `#` (nth), and `W` (closest weekday) modifiers, which are heavily inspired by their implementation in the Quartz scheduler.

Rather than defining a new, proprietary syntax, OCPS adopts these proven concepts to provide a standard solution for common scheduling requirements, such as "run on the last Friday of the month." This approach promotes interoperability and leverages a syntax that is already familiar to many developers.

-----

## 3. Conformance

An implementation is "OCPS 1.3 Compliant" if it meets all OCPS 1.2 requirements and correctly implements the special characters defined herein.

-----

## 4. New Special Characters in OCPS 1.3

The `L` and `W` modifiers defined in this section MUST be treated as case-sensitive.

### 4.1. `L` (Last) Modifier
The `L` character can be used in the `Day of Month` and `Day of Week` fields.

* **In `Day of Month`:** `L` stands for the last day of the month.
    * **Example:** `0 0 L * *` triggers at midnight on the last day of every month (e.g., Jan 31, Feb 28/29, etc.).
* **In `Day of Week`:** `L` specifies the last occurrence of a given weekday in the month. It can be used by itself (e.g., `5L` for the last Friday) or with a hash (`5#L`). For clarity, the `#L` format is RECOMMENDED.
    * **Example:** `0 0 * * 5L` or `0 0 * * FRI#L` triggers at midnight on the last Friday of every month.

### 4.2. `#` (Nth) Modifier

The `#` character is used in the `Day of Week` field to specify the "nth" occurrence of a weekday in the month.

  * **Format:** `D#N`, where `D` is the day of the week number (0-7) and `N` is the occurrence (1-5).
  * **Example:** `0 0 * * 2#3` triggers at midnight on the third Tuesday of every month.
  * **Example:** `0 0 * * MON#1` triggers at midnight on the first Monday of every month.

### 4.3. `W` (Closest Weekday) Modifier

The `W` character can be used in the `Day of Month` field to find the closest weekday (Monday-Friday) to a given date.

* **Behavior:**
    1.  If the specified day of the month is a weekday, the trigger is on that day.
    2.  If the specified day is a Saturday, the trigger is on the preceding Friday.
    3.  If the specified day is a Sunday, the trigger is on the following Monday.
    4.  The modifier **will not cross month boundaries**. If a weekend day is at the beginning or end of the month, the search for the nearest weekday is restricted to within that month.

* **Example (`15W`):** `0 12 15W * *` will trigger at noon on the weekday closest to the 15th.
    * If the 15th is a Wednesday, it triggers on the 15th.
    * If the 15th is a Saturday, it triggers on Friday the 14th.
    * If the 15th is a Sunday, it triggers on Monday the 16th.

* **Month Boundary Example (`1W`):** `0 12 1W * *` will trigger at noon on the closest weekday to the 1st of the month.
    * If the 1st is a Saturday, it triggers on **Monday the 3rd**, as moving to the previous month is not allowed.

* **Constraint:** `W` modifies a single day number (1-31). It cannot be combined with a range, a step or a wildcard: `1-15W`, `1W/2`, `*/5W` and `*W` are invalid, as are `W` on its own and day numbers outside 1-31 (such as `0W` or `32W`).

* **Lists:** A `W`-modified day can be an item in a list. Each item is evaluated on its own, as for any other list (see OCPS 1.0), and the field matches the union of the items. A list can also contain plain values, ranges, `L` and `LW`.
    * **Example:** `0 12 1W,15W,LW * *` triggers at noon on the weekdays closest to the 1st and the 15th, and on the last weekday of the month.
    * If two items resolve to the same day (for example `1W,2W` when the 1st is a Saturday), the job runs once on that day.

#### 4.3.1. Behavior with Non-Existing Days

When the `W` modifier is used with a day number that does not exist in a particular month (e.g., `31W` in February), the pattern **will not match any date in that month**. The job will simply not be scheduled to run during those months.

* **Example:** `0 12 31W * *` triggers at noon on the nearest weekday to the 31st.
    * In months with 31 days (Jan, Mar, May, Jul, Aug, Oct, Dec), it triggers on the closest weekday **within that month**:
        * If the 31st is a weekday (Mon–Fri), it triggers on the 31st.
        * If the 31st is a Saturday, it triggers on Friday the 30th.
        * If the 31st is a Sunday, it **cannot** move to Monday the 1st (next month), so it triggers on Friday the 29th.
    * In months with fewer days (Feb, Apr, Jun, Sep, Nov), the pattern does not match and the job does not run.

To schedule on the last weekday of every month regardless of month length, combine `L` and `W` as `LW`:

* **Token form (`LW`):** In the `Day of Month` field, `LW` is a single, reserved token that means "the last weekday of the month." It is not interpreted as `L` applied to a `W`-modified day number.
* **Example:** `0 12 LW * *` triggers at noon on the last weekday of the month.
    * If the last day is a weekday, it triggers on that day.
    * If the last day is a weekend, it triggers on the preceding Friday.
* **Invalid combinations:** In the `Day of Month` field, `LW` is valid only as a whole list item. Other `L`/`W` combinations (such as `1LW`, `L1W`, `LLW` or `WL`), and ranges or steps that involve `L`, `LW` or a `W`-modified day (such as `L-LW` or `LW/2`), are INVALID and **MUST NOT** be accepted by compliant parsers.
