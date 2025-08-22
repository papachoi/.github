name: "🐞 Bug report"
labels: bug
description: Report a bug
body:
  - type: textarea
    id: what
    attributes:
      label: What happened?
      description: What did you expect vs. what happened?
    validations:
      required: true
  - type: textarea
    id: repro
    attributes:
      label: Reproduction
      description: Steps or a minimal snippet
      render: bash
  - type: input
    id: env
    attributes:
      label: Environment
      description: OS / Python/Node / CLI versions
