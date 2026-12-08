# Chapter 1 — From Writing Code to Governing Software

> **In one sentence:** Learn to decide whether an AI-assisted change is ready to ship by tracing one requirement to evidence.

## Learning objectives

- Write an acceptance criterion that identifies the actor, action, and expected result.
- Distinguish evidence about file format from evidence about access to records.
- Identify a decision that requires an engineer or a product owner.

## 1. Context and motivation

A school wants each student to download their own attendance. The assistant generates a CSV file, a text format that stores rows in columns separated by commas. A developer opens the file and sees sensible dates. That observation answers a small question about the format. The release decision depends on a larger one. Under what conditions may this student receive these rows?

The word *own* carries most of the engineering work. The school decides who may see a record. The team must turn that decision into behavior and show that the system follows it. A model can propose a rule, but the school must recognize it as its rule.

## 2. Key concepts

An **acceptance criterion** is an observable condition a change must meet. For this feature, one criterion is “a signed-in student with no attendance records receives a file containing only the column headings.” You can prepare that student, run the export, and compare the file with the expected result.

**Authorization** decides whether an actor may perform an action on a resource. Here the actor is a particular student and the resources are individual attendance records. The corresponding **invariant**, a property that must hold every time, is “every exported row belongs to the student identified by the signed-in session.” A session is the server's way to associate a series of requests with the same signed-in user.

## 3. How it works (under the hood)

Trace the export in four steps. The server identifies the student from the session. A data query selects that student's records by stable identifier. A formatter writes the allowed columns. The response sends the finished file to the student. Each step offers different evidence. Reading the formatter tells you which columns it writes. Reading the query tells you which rows can reach it. A test that checks only the headings observes the third step.

Writing code by hand still matters. When records use an old identifier, someone must understand the existing data and implement a correct mapping. Generating the mapping quickly has little value until the team knows whether old and new identifiers correspond one to one.

## 4. Guided example

Set up three fictional students. IDs 17 and 42 share the display name Ari. ID 58 has no attendance yet.

| Student ID | Display name | Attendance date |
| --- | --- | --- |
| 17 | Ari | 2026-03-02 |
| 42 | Ari | 2026-03-03 |

Before trying the feature, write down the expected file for each session. Student 17 should see March 2 only. Student 42 should see March 3 only. Student 58 should see headings only. If the first two exports are identical, inspect the row selection before changing the CSV formatting.

Keep the two-Ari case as a **regression test**, a repeatable check that detects a return of a corrected mistake. Record the expected dates in the test itself. If the test calculates them with the same query as the exporter, one mistaken query can make both agree.

## 5. Where AI fails here (typical mistakes)

An assistant shown a screen mockup may choose the display name because that is the only identifier visible. Another suggestion might test the status code and filename. Both observations are consistent with a mix-up between two students. Ask the assistant to show where the selected identifier comes from, then inspect that path yourself.

A second risk is an invented policy. “Staff may export on behalf of a student” sounds plausible. It introduces a new actor and needs a separate decision about who counts as staff, under what conditions, and what gets recorded. Keep the student feature small enough to review on its own.

## 6. Practical checklist

- [ ] Name the actor and the data covered by the rule.
- [ ] Follow the identifier from the session to row selection.
- [ ] Predict results for two people with the same display name.
- [ ] Check the empty result and record who can approve a policy change.

## 7. Exercises

1. The team adds a fourth student, Erin, with two attendance dates. Write one criterion that detects a dropped record and another that detects an extra record.
2. A reviewer reports “the download test passed.” Ask two questions that would let you judge the evidence.

[Compare your answers](../exercises/01-solutions.md).

## 8. Summary

A feature request becomes reviewable when the team can name its rule, locate the code that enforces it, and predict what a discriminating check will show. For the attendance export, that work starts with a student identifier and ends with a file whose rows someone has actually checked.

## 9. Further reading

- For secure development practices across a project, read the [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final).
- For examples of verifiable security requirements, see [OWASP ASVS](https://asvs.owasp.org/).
- For one assistant's documented limits, read [GitHub's inline suggestions application card](https://docs.github.com/en/copilot/responsible-use/inline-suggestions).
