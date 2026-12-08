# Chapter 3 — The New Professional Profile

> **In one sentence:** Practice owning a change from its first requirement through the decision to release, observe, or withdraw it.

## Learning objectives

- Assign a decision, an owner, and an observable result to each stage of a change.
- Explain how a performance improvement can change a security assumption.
- Write a release note that states an unresolved risk and a condition for withdrawal.

## 1. Context and motivation

The attendance export now selects the right rows. A teacher reports that large files take too long to download. An assistant suggests preparing each file overnight. Accepting that suggestion changes when the system decides which records belong in the download. If a school corrects a record this morning, whose version will a student receive this afternoon?

The ability to write a faster exporter matters. So does recognizing that a speed improvement has created a question for the person who owns the attendance policy.

## 2. Key concepts

A **threat model** describes what the system protects, what could go wrong, and how the team plans to reduce the risk. In this example, a prepared file could disclose information that the student is no longer entitled to receive. Draw the preparation job, file store, and download handler. Mark every place that decides whose information may move to the next step.

**Rollback** means returning to a previously working version or configuration. Restoring yesterday's handler may prevent new file downloads. Prepared files already in storage still need an owner and an explicit retention decision.

## 3. How it works (under the hood)

An on-demand export reads current records for the request. An overnight job takes a snapshot, a copy of the records at one point in time. Later, the download handler reads the snapshot. Between the two events, a student's access or the records themselves may change.

Three skills now meet. Someone who understands execution can locate both reads. Someone who understands policy can state which changes must take effect immediately. Someone who operates the service can identify how to disable prepared downloads. On a small project, one engineer may practice all three skills during a single review.

## 4. Guided example

Use a timeline. At 02:00 the job prepares Ari's file. At 09:00 the school removes a record entered in error. At 11:00 Ari requests an export. Suppose the school requires corrections to apply to every subsequent download. The overnight file fails that requirement.

| Decision | Owner in this example | Evidence before release |
| --- | --- | --- |
| How soon must a correction appear? | School records lead | Written rule covering the 09:00 correction |
| How does the handler know a file is current? | Implementing engineer | A check that compares the record revision with the prepared revision |
| What happens if the revisions differ? | Reviewer | A test showing the old file is withheld and fresh data is used |
| How can the team withdraw the feature? | Service operator | A rehearsal that disables prepared downloads and checks stored file access |

Write one release decision from the table. “Keep on-demand downloads enabled. Enable prepared files after a test demonstrates that a correction takes effect before the next download.” This tells the next reviewer which observation would change the decision. Measuring faster downloads alone cannot resolve it.

## 5. Where AI fails here (typical mistakes)

An assistant can suggest a fixed expiry time for every file. An hour may sound short, yet a correction entered one minute after preparation would still be absent for almost an hour. Only the school can decide whether that delay is acceptable.

Another suggestion might log every exported row to make incidents easier to investigate. The log would then hold a second copy of attendance data. Ask what question the operator needs to answer. A release identifier, a refresh outcome, and a count of discarded stale files may answer it with less exposure.

## 6. Practical checklist

- [ ] Ask who owns the policy and who can stop the feature.
- [ ] Trace what can change between preparation and delivery.
- [ ] Choose a check that distinguishes fresh from stale data.
- [ ] Rehearse withdrawal and identify what happens to files already created.

## 7. Exercises

1. A student loses access after a file has been prepared. Add a row to the decision table that covers access at download time.
2. Plan one short practice session for a junior engineer. Choose one artifact they will produce and one observation a peer can use to assess it.

[Compare your answers](../exercises/03-solutions.md).

## 8. Summary

The release decision connected five activities. The team specified a freshness rule, reviewed a design, modeled a failure, verified the behavior, and planned how to operate the change. These skills grow through practice on small changes with real decisions and observable results.

## 9. Further reading

- For assigning and preparing people to carry out secure development practices, see the [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final).
- For application requirements that a reviewer can verify, see [OWASP ASVS](https://asvs.owasp.org/).
- For responsibilities involved in managing AI risk, read the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
