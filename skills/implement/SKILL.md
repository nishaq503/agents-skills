---
name: implement
description: "Implement a piece of work based on a ticket or a handoff document."
disable-model-invocation: true
---

Implement the work described by the user.
If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker, and assign the ticket to yourself.
If the user provides a handoff document, read it carefully.
If the reference is ambiguous, ask.

Use the "ponytail" and "tdd" skills for this project.
If the work involves frontend work, use the "impeccable" skill as well.
Use any language-specific skills as needed for the project, e.g., "rust-skills" for Rust and "modern-python" for Python, etc.

Update the ticket with the progress made during implementation.
If appropriate, close the ticket and amend the spec it was based on.
If any risks or open questions arose during implementation, document them in docs/future-work.md along with the trigger that would require revisiting them.
