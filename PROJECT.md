# PatchLens

### Agentic Code Review & Historical Bug Detection Platform

> An AI-powered developer tool that analyzes code changes, detects security vulnerabilities,
> error-handling issues, and missing test coverage, and evaluates its reliability against
> real historical bugs from open-source projects.

---

## 1. Problem Statement

Code review is one of the most important parts of software development, but reviewing
changes manually can be time-consuming and error-prone.

Developers and reviewers can miss:

- Security vulnerabilities
- Missing error handling
- Incorrect logic
- Edge cases
- Missing tests
- Risky changes

AI-based code review tools can help, but they can also produce:

- False positives
- Duplicate findings
- Low-quality recommendations
- Missed vulnerabilities

PatchLens aims to solve both problems:

1. Provide structured, actionable AI-assisted code reviews.
2. Measure how reliably the reviewer detects real-world software bugs.

---

# 2. Core Idea

PatchLens has two major modes.

## Mode A — Developer Review

A developer provides a GitHub Pull Request, commit, or code diff.

PatchLens analyzes the changes using multiple specialized agents.

```text
GitHub PR / Commit
        |
        v
   Change Analyzer
        |
        v
+-------+-------+-------+
|               |       |
v               v       v
Security     Error    Test
Agent        Agent    Agent
|               |       |
+-------+-------+-------+
        |
        v
 Review Aggregator
        |
        v
 Structured Review