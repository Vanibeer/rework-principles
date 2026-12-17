# REWORK in Software Development

## The situation

A request asks for a new settings framework to support one additional preference.

## The REWORK response

Before introducing a framework, inspect the current settings implementation. Can the existing pattern support the preference with a small, well-tested change?

If yes, extend the existing pattern. If not, explain the concrete limitation and propose the smallest change that resolves it.

## The review questions

- Is this abstraction needed by a real requirement or only a hypothetical future use?
- Are we duplicating functionality already present?
- What existing behavior could this change break?
- What is the smallest meaningful test?
- Can the change be rolled back easily?

## The standard

Do not optimize for fewer lines at any cost. Optimize for the smallest understandable change that remains correct, secure, and maintainable.
