# Preface

A school asks for a button that lets a student download their attendance record. An assistant writes the handler, the button appears, and a sample download opens. A reviewer asks one more question. If two students have the same name, which record will the button return?

You can answer that question by reading a few lines of code. Deciding what the code *should* do takes another kind of work. Someone must know how the school identifies students, which staff may act for them, and what the application should do when a record is missing. A faster implementation leaves those decisions just as important as before.

This book follows those decisions from an initial request to a running system. We use AI assistants because they make a familiar engineering problem easy to see. A plausible implementation can arrive before anyone has agreed on the behavior. The person who accepts a change needs to understand it well enough to explain what could fail and how the team would find out.

## How to read

You need a basic understanding of variables, functions, and APIs. Start with Part I for a method you can use in your next review. Later parts follow a request through a running program, introduce design and testing techniques, and apply them to secure development.

Keep a page beside you as you read. For each example, write down one claim, one observation that would support it, and one result that would change your mind. For the attendance button, a claim might be “each student sees only their own rows.” A download containing the right student is weak evidence if the sample database contains only one student. Add a second student before you run the check.

Try the exercises before opening their solutions. Some ask you to make a release decision. A different decision can be defensible if you state your assumptions and can identify the evidence you still need.

[English contents](../README.md)
