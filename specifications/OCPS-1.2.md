# OCPS 1.2: Second and Year-Level Precision

**Status:** FINAL  
**Revision:** 1  
**Date:** 2026-12-18

## 1. Introduction

This document defines version 1.2 of the Open Cron Pattern Specification (OCPS). It is a backward-compatible superset of [OCPS 1.1](./OCPS-1.1.md) that adds two optional fields for higher-precision scheduling: a leading `Second` field and a trailing `Year` field. Its primary goal is to standardize the six- and seven-field formats that are already widely used by scheduling libraries.

---
## 2. Design Rationale

OCPS 1.2 retains the OCPS 1.0 and 1.1 design: a stable foundation codifying the Vixie/ISC cron dialect with explicit rules for ambiguous edge cases, and the predefined schedules of Vixie cron. Predefined schedules have been a feature of Vixie cron and its derivatives for many years; OCPS 1.1 formalized the most common set of nicknames, including the event-based `@reboot`, which is valid at parse time but may be rejected at run time.

OCPS 1.2 extends the temporal resolution of the pattern. An optional `Second` field addresses the need for sub-minute scheduling, a frequent requirement in application schedulers, distributed systems and monitoring. An optional `Year` field allows long-term and bounded schedules without external logic.

Backward compatibility is the critical constraint. Both fields are optional, so every valid five-field pattern of earlier versions remains valid and behaves identically. The `Second` field is prepended and the `Year` field appended, following the layout used by Quartz, Spring and most libraries that support these fields. Only the field order is shared: field values keep the OCPS meaning, so a Quartz pattern is not necessarily an OCPS pattern with the same schedule (Quartz numbers the days of the week `1-7` starting with Sunday, where OCPS uses `0-7` with `0` and `7` as Sunday). Six-field patterns are therefore always read with a leading `Second` field. Dialects that use a six-field format with a trailing year and no seconds (for example Amazon EventBridge) are not compatible with OCPS. The standard year range `1970-2199` starts at the Unix epoch and is wide enough for practical scheduling, while its finite upper bound protects searches for patterns that never match.

---
## 3. Conformance

An implementation is considered "OCPS 1.2 Compliant" if it meets all OCPS 1.1 requirements and correctly implements the `Second` and `Year` fields defined in Section 8. In its default configuration (Section 6.3), a compliant parser MUST accept five-, six- and seven-field patterns and interpret them as defined in Section 4.1. Any pattern valid in OCPS 1.2 MUST remain valid and produce an identical schedule in all future versions of the specification.

---
## 4. Pattern Format

### 4.1. Structure
An OCPS 1.2 pattern MUST be either a nickname as defined in Section 7 or consist of five, six, or seven fields separated by whitespace. The number of fields determines how the fields are interpreted:

| Fields | Format |
| :--- | :--- |
| 5 | `MINUTE HOUR DAY-OF-MONTH MONTH DAY-OF-WEEK` |
| 6 | `SECOND MINUTE HOUR DAY-OF-MONTH MONTH DAY-OF-WEEK` |
| 7 | `SECOND MINUTE HOUR DAY-OF-MONTH MONTH DAY-OF-WEEK YEAR` |

A compliant parser MUST adhere to the following rules:
* A field-based pattern MUST be rejected if it contains any characters not explicitly allowed by Section 4.3, by raising a clear parsing error.
* Any leading or trailing whitespace from the entire string MUST be ignored.
* One or more consecutive whitespace characters MUST be treated as a single delimiter.
* A pattern with any other number of fields MUST be rejected as a parsing error.
* Fields are positional. The `Year` field cannot be given without the `Second` field: a six-field pattern is always interpreted with a leading `Second` field.

### 4.2. Field Values

| Field | Required | Allowed Values |
| :--- | :--- | :--- |
| **Second** | No | 0-59 |
| **Minute** | Yes | 0-59 |
| **Hour** | Yes | 0-23 |
| **Day of Month** | Yes | 1-31 |
| **Month** | Yes | 1-12 or JAN-DEC |
| **Day of Week** | Yes | 0-7 or SUN-SAT |
| **Year** | No | 1970-2199, or the documented supported range (Section 8.3) |

* Month and Day of Week names MUST be treated as case-insensitive.
* In the Day of Week field, `0` and `7` MUST both be treated as Sunday.

#### Month Name Equivalents

| Name | Numeric Value |
| :--- | :--- |
| JAN | 1 |
| FEB | 2 |
| MAR | 3 |
| APR | 4 |
| MAY | 5 |
| JUN | 6 |
| JUL | 7 |
| AUG | 8 |
| SEP | 9 |
| OCT | 10 |
| NOV | 11 |
| DEC | 12 |

#### Day of Week Name Equivalents

| Name | Numeric Value |
| :--- | :--- |
| SUN | 0 or 7 |
| MON | 1 |
| TUE | 2 |
| WED | 3 |
| THU | 4 |
| FRI | 5 |
| SAT | 6 |

### 4.3. Character Set

After converting any textual representations (e.g., `JAN`, `SUN`) to their numeric equivalents, a five-, six- or seven-field pattern MUST only contain characters from the following set:

* **Whitespace:** Space (`U+0020`) or horizontal tab (`U+0009`).
* **Digits:** `0123456789`
* **Special Characters:** `*,-/`

---
## 5. Special Characters

| Character | Name | Example | Description |
| :--- | :--- | :--- | :--- |
| `*` | Wildcard | `* * * * *` | Matches every allowed value for the field. |
| `,` | List Separator | `0,15,30,45` | Specifies a list of individual values. |
| `-` | Range | `9-17` | Specifies an inclusive range of values. |
| `/` | Step | `5-59/15` | Specifies an interval. The step operates on the range it modifies, yielding `5,20,35,50` for this example. |

### 5.1. Combining Special Characters

In OCPS 1.2, the special characters are combined within a single field to create complex schedules. The combination follows a specific order of operations.

1.  **List Separation (`,`)**: The comma is the top-level separator. It breaks a field into a list of independent sub-expressions. The final set of values for the field is the union (logical `OR`) of the results of each sub-expression. A parser MUST parse and validate every sub-expression in the list, even if an earlier sub-expression already yields the full possible range for the field.
2.  **Range (`-`) or Wildcard (`*`)**: Within each sub-expression, a range (`10-20`) or a wildcard (`*`) defines the initial set of numbers. A wildcard is equivalent to the full possible range for that field (e.g., `0-59` for minutes). Accordingly, an unrestricted wildcard MAY appear as one entry within a list (e.g., `*,1-30`), and if all other entries are valid the resulting set for the field is still the full possible range. For the `Year` field, Section 8.3 defines which years a stepped wildcard (`*/N`) matches.
3.  **Step (`/`)**: The step is an operator that filters the set generated by a range or wildcard. The resulting set includes the lowest value of the range, plus every N-th value after that (where N is the step value) which also falls within the range.

---
## 6. Operational Semantics

### 6.1. Logical Combination of Day of Month and Day of Week
When both the `Day of Month` and `Day of Week` fields are restricted, a match occurs if **either** field matches the current date. This is a logical `OR`.

For this rule, a field is unrestricted only when its first list sub-expression is `*`. Any other form is restricted, even if it evaluates to the full field range (e.g., `1-31` in the day-of-month field). This preserves Vixie-compatible day-field behavior while still allowing `*` inside lists (e.g., `*,1` is unrestricted).

* **Example:** The pattern `0 12 1 * MON` will trigger at noon on the first day of every month, AND at noon on every Monday.

### 6.2. Error Handling and Edge Cases

#### Out-of-Range Values
A parser MUST reject a pattern if any numeric value falls outside the allowed range for its field (e.g., `60` in the minute field, `32` in the day-of-month field). This MUST be treated as a parsing error. This requirement applies to every list sub-expression independently; for example, `*,*,61` in the minute field is a parsing error even though `*` already covers the full range.

#### Invalid Ranges
A range `A-B` where `A` is greater than `B` is invalid. A parser MUST treat this as a parsing error.

#### Invalid Step Syntax
A parser MUST reject the following step-related patterns as parsing errors:
* A step value of `0` (e.g., `*/0`), as it has no logical definition.
* A step operator not preceded by `*` or a full range `A-B` (e.g., `/30`, `0/15`, or `10/10`). The `/` character MUST be preceded by either `*` or a range in the form `A-B` where both A and B are specified (e.g., `*/30` or `10-50/10` are valid, but `/30`, `0/15`, or `10/10` are not).

#### Impossible Date Combinations
A pattern containing a valid but impossible date (e.g., `* * 31 2 *` for February 31st, or `0 0 0 29 2 * 2025` for February 29th in a common year) MUST be considered syntactically valid and MUST NOT cause a parsing error. The same applies to a pattern whose `Year` field only matches years that have already passed.

Implementations that provide iterators to find the next or previous occurrences of a schedule (e.g., `findNextRun()`) SHOULD throw a runtime error or otherwise indicate that no valid run time can ever be found for such a pattern.

### 6.3. Implementation-Specific Configurations
To allow for flexibility while maintaining a stable standard, the following rules apply to implementation-specific configurations:

* An implementation MAY provide configuration options that alter the default behaviors defined in this specification.
* Compliance with this specification MUST be evaluated based on the implementation's default, unconfigured behavior.

### 6.4. Time Zone Handling

OCPS 1.2 patterns are **timezone-agnostic**.

A compliant parser or scheduler MUST interpret the pattern against the implementation's local time. The mechanism for defining this local time is an implementation detail, as per Section 6.3.

---
## 7. Predefined Schedules ("Nicknames")

### 7.1. Nicknames
OCPS 1.1 added support for nicknames as aliases for common patterns. Nicknames MUST be treated as case-sensitive. Leading and trailing whitespace around a nickname MUST be ignored, as in Section 4.1. An implementation MUST recognize the following strings, which MUST NOT be combined with a field-based pattern or any other token. The equivalent patterns are normative.

| Nickname | Equivalent 5-Field Pattern | Description |
| :--- | :--- | :--- |
| `@yearly` / `@annually`| `0 0 1 1 *` | On January 1st at midnight. |
| `@monthly` | `0 0 1 * *` | On the first day of the month at midnight. |
| `@weekly` | `0 0 * * 0` | Every Sunday at midnight. |
| `@daily` / `@midnight` | `0 0 * * *` | Every day at midnight. |
| `@hourly` | `0 * * * *` | At the start of every hour. |
| `@reboot` | N/A | Run once at startup. |

Because the equivalent patterns are ordinary OCPS 1.0 patterns, the day-field semantics of Section 6.1 apply to them unchanged. In terms of the seven-field format, each equivalent pattern has a `Second` value of `0` and a `Year` value of `*` (e.g., `@daily` is `0 0 0 * * * *`).

### 7.2. Special Handling for `@reboot`

The `@reboot` nickname is a special case, as it is not time-based but event-based. It has no 5-field equivalent, so Sections 6.1 and 6.2 do not apply to it.

* A compliant parser **MUST** recognize `@reboot` as a valid pattern.
* If an implementation's execution environment does not support a "startup" or "reboot" event (for example, a browser or a serverless environment), the implementation **MAY** reject the pattern at runtime. If rejected, it **SHOULD** provide a clear error message stating that `@reboot` is unsupported in the current context. It **MUST NOT** be treated as a syntax error during parsing.

---
## 8. Second and Year Fields

### 8.1. Second Field

The optional `Second` field is the first field of a six- or seven-field pattern. Its allowed range is `0-59`, and it supports all expressions defined in Section 5.

* If the `Second` field is present, a time matches only when its second also matches the field.
* If the `Second` field is omitted (a five-field pattern), it MUST be treated as `0`. A five-field pattern therefore matches only at the start of a minute, exactly as in OCPS 1.0.
* Leap seconds (`60`) are outside the allowed range and MUST be rejected as for any out-of-range value (Section 6.2).

### 8.2. Year Field

The optional `Year` field is the last field of a seven-field pattern. It supports individual years (e.g., `2025`), ranges (e.g., `2025-2030`), lists (e.g., `2025,2027`), wildcards and step values (e.g., `*/2`), as defined in Section 5.

* If the `Year` field is present, a time matches only when its year also matches the field.
* If the `Year` field is omitted (a five- or six-field pattern), it MUST be treated as `*` (every year).

**Example Patterns:**

| Pattern | Description |
| :--- | :--- |
| `* * * * * *` | Every second. |
| `*/15 * * * * *` | Every 15 seconds (at seconds 0, 15, 30 and 45). |
| `0 15 10 * * * 2025` | At 10:15:00 every day in 2025 only. |
| `0 0 12 1 1 * 2025-2030` | At 12:00:00 on January 1st of every year from 2025 through 2030. |
| `0 0 0 1 1 * */2` | At midnight on January 1st of every even year. |
| `0 0 0 1 1 * */4` | At midnight on January 1st of every year divisible by 4 (1972, 1976, ...). |
| `0 0 0 1 1 * 1971-2199/2` | At midnight on January 1st of every odd year from 1971 through 2199. |

### 8.3. Year Range

* **Supported Range:** The standard range of the `Year` field is `1970-2199`. A compliant implementation MUST support at least this range. An implementation MUST reject year values outside its documented supported range as a parsing error, as for any out-of-range value (Section 6.2). Without a documented extension, the supported range is `1970-2199`.
* **Wildcard Stepping:** A stepped wildcard `*/N` in the `Year` field matches every year `Y` within the supported range for which `Y mod N = 0`. This is the same set as stepping from year `0`, and it does not depend on the supported range. For example, `*/2` matches the even years 1970, 1972, ..., 2198, `*/4` matches 1972, 1976, ..., 2196, and `*/100` matches 2000 and 2100. Unlike Section 5.1, the step does not begin at the lowest value of the range: with the standard range, `*/4` does not match `1970`. To step from another year, use an explicit range: `1971-2199/2` matches the odd years and `1970-2199/4` matches 1970, 1974, ..., 2198.
* **Extending the Range:** An implementation MAY support a wider year range than `1970-2199` (e.g., for historical date processing or far-future scheduling). Such an extension MUST satisfy all of the following:
    1. The supported range MUST be documented.
    2. Explicit year values, ranges, lists, wildcards and stepped expressions (e.g., `*/2` and `2000-2100/5`) MUST be parsed and validated against the documented supported range.
    3. The wildcard stepping rule above applies unchanged, so `*/N` selects the same years in every compliant implementation within the range they both support.
* **Portability:** Explicit values, ranges, lists, `*`, wildcard steps and steps over an explicit range select the same years in every compliant implementation within the standard range. Years outside the standard range are portable only between implementations whose documented ranges include them.
* **Error Handling:** An attempt to find an occurrence outside the implementation's supported range SHOULD fail with a runtime error or otherwise indicate that no valid run time exists within that range. The finite range also bounds searches for patterns that can never match.

---
## Appendix A: Revision History

| Revision | Date | Author(s) | Description of Changes |
| :--- | :--- | :--- | :--- |
| 1 | 2026-12-18 | The OCPS Authors | Initial publication of the 1.2 specification. Includes OCPS 1.1 revision 1 and OCPS 1.0 revision 3. Adds the optional `Second` and `Year` fields, six- and seven-field patterns, the standard year range `1970-2199`, wildcard year steps (`*/N` matches years divisible by `N`) and the rules for extending the range. |
