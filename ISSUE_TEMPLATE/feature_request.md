name: "✨ Feature request"
labels: enhancement
description: Propose an improvement
body:
  - type: textarea
    id: problem
    attributes:
      label: Problem / context
    validations:
      required: true
  - type: textarea
    id: proposal
    attributes:
      label: Proposed solution
      description: What would you build? API/UX?
      render: markdown
