# GitHub Flow Manager

GitHub Flow Manager is a small agent skill for branch hygiene, PR flow, merge promotion, and optional GitHub teaching mode.

It keeps one promotion path:

```text
feature/* -> dev -> staging -> main
```

## Optional Companion

[Anti-AI UI](https://github.com/henryvn27/anti-ai-ui) pairs well with this skill when a PR touches frontend or user-facing copy. GitHub Flow Manager handles branch and PR discipline; Anti-AI UI handles anti-generic interface guidance and React patterns.

## Install

Install this repo as an agent skill, then invoke `github-flow-manager` when starting or finishing GitHub-backed work.

## Progress HTML

This repo has a root [progress.html](progress.html) status surface.

Agent rule: if `progress.html` exists, update it after meaningful lifecycle changes and before final response. Keep the current goal, Do next, progress bar, latest update, slice/chunk states, timestamps, next actions, and verification evidence current. Do not install hooks, watchers, daemons, or wrappers.
