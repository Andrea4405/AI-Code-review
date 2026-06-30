# PR Sentinel — AI Code Reviewer

A lightweight AI-powered code review tool that mimics how automated PR
bots (like CodeRabbit, Codacy, or Codity) flag issues in pull requests.

Paste any code snippet and get back line-flagged findings — bugs,
security risks, and style issues — ranked by severity, plus a one-line
verdict. Built as a single-file prototype to explore how LLM-based code
review tools work under the hood: structured prompting, forced JSON
output, and severity-based triage to cut down on review noise.

# How it works


User pastes a code snippet into the input pane
A system prompt instructs Claude (Anthropic's LLM) to act as an
automated PR reviewer and return strict JSON
Findings are parsed and rendered as diff-style annotated rows,
color-coded by severity (high / medium / low)


# Stack


HTML / CSS / vanilla JavaScript (no framework, no build step)
Anthropic Claude API (claude-sonnet-4-6) for the review logic
Prompt engineering: system-prompt constraints + structured JSON output
to keep responses reliable and parseable


# Tools used


Anthropic Claude API (claude-sonnet-4-6) — core LLM for code analysis
HTML / CSS / JavaScript — frontend, no framework
Prompt engineering — system prompts + structured JSON output design
Fetch API — handling async requests and parsing model responses
JSON schema design — constraining LLM output into a predictable,
renderable format


# Note

This version runs as a Claude.ai artifact, which proxies the API call —
it isn't a standalone deployed app. A production version would route
the request through a backend (Node/Flask) to securely hold the API key
and would have its own dedicated rate limits, instead of sharing the
Claude.ai session's usage allowance.

# Example

Input:

jsfunction getUser(id) {
  const user = db.query('SELECT * FROM users WHERE id = ' + id);
  return user;
}

Output: flags a SQL injection risk (high severity) on the query line,
plus a verdict noting the function is otherwise simple but unsafe for
production use without parameterized queries.
