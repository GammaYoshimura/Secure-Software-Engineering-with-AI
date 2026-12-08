# Chapter 2 — How AI Coding Assistants Work

> **In one sentence:** Trace what a coding assistant could see and do before trusting its answer about a repository.

## Learning objectives

- Inventory the information available to an assistant for a single response.
- Distinguish a proposed tool call from an observed tool result.
- Design an independent check for a claim about a function in a repository.

## 1. Context and motivation

You ask where the attendance export gets its student identifier. The assistant gives you a filename, a function name, and a clear explanation. You open the file and cannot find that function. Before rephrasing the question, check how the assistant obtained its information. Was the relevant file in its input? Could it search the repository? Did it actually do so?

## 2. Key concepts

A **language model** estimates which **tokens** can follow a sequence. Tokens are units of text and may contain only part of a word. During training, the model learns patterns that help it make these predictions. At use time, those patterns help it produce familiar structures such as functions and explanations.

The **context** is the information supplied for a response. It may include your request, selected source files, instructions, and results from tools. What enters the context depends on the application. An unsupported detail that sounds factual is sometimes called a **hallucination**. A plausible name such as `current_student` can arise even when a project uses a different name.

## 3. How it works (under the hood)

Imagine the editor sends the open export handler and your question. The model generates output based on that input. If the editor supports tools, the output might contain a **tool call**, a structured request for an operation such as reading a file. The application decides whether the operation is allowed, executes it if permitted, and can supply the result in a later model input.

An **agent** can repeat this cycle to pursue a task over several steps. A tool request, the actual operation, its result, and the final explanation are four separate events. An observed file read supports a claim about that file at that revision. It leaves questions about runtime behavior and other files open.

## 4. Guided example

Consider a paper exercise with two fictional files. The first file, `attendance/export.py`, calls `student_for_session(session)` and passes the returned ID to the data query. The second, `identity/school.py`, defines that function. Only the first file is initially visible.

| Claim | What the first file establishes | Next source of evidence |
| --- | --- | --- |
| The export calls a function with the session. | The call and its argument are visible. | Inspect the call site for the exact identifier passed to the query. |
| The function rejects expired sessions. | The body is outside the visible file. | Read the definition and inspect how expiry is checked. |
| Expired sessions cannot download a file. | The whole request path is outside the excerpt. | Exercise an expired fictional session through the export entry point. |

Give the assistant the first excerpt and ask it to separate observations from assumptions. Then provide the definition. A good revised answer should name which uncertainty the second file resolved. Even if the function checks expiry, the caller's handling of a missing identity still needs inspection.

## 5. Where AI fails here (typical mistakes)

An assistant can fill a missing function body with a conventional implementation and explain it as if it had read it. A search result from another branch can also support an accurate explanation of the wrong revision. Record the branch or commit along with the path when the difference matters.

A tool can fail while the conversation continues. If a file read returned “permission denied,” the assistant has learned something about access, but nothing about the contents. A later confident summary does not supply that missing observation.

## 6. Practical checklist

- [ ] Record the question and the code revision.
- [ ] Identify the files and tool results available to the assistant.
- [ ] For each behavioral claim, name a check that could disprove it.
- [ ] Use fictional data and the smallest permissions needed for the task.

## 7. Exercises

1. An assistant says “all tests passed.” Its transcript contains a suggested test command and no result. What evidence would you request before reporting success?
2. The identity function checks expiry. Give one reason an expired session might still receive an export, and one focused check.

[Compare your answers](../exercises/02-solutions.md).

## 8. Summary

The assistant can help locate evidence when its application supplies the relevant context and tools. Keep the chain visible from input, through observed results, to each claim. Any missing link becomes a specific question for the next inspection.

## 9. Further reading

- For the inputs used by one coding assistant, see [GitHub's inline suggestions application card](https://docs.github.com/en/copilot/responsible-use/inline-suggestions).
- For a concrete tool request and result cycle, read [OpenAI's function calling guide](https://developers.openai.com/api/docs/guides/function-calling).
- For a broader treatment of how organizations evaluate AI risks, see the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
