# goals

This repository contains GOAL.md-style evaluation objectives for the Peanut Gallery Emotion Engine.

## Structure

Each goal is a single markdown file at the root of this directory:

```text
goals/
├── video-ad-evaluation.md
├── audio-evaluation.md
├── image-evaluation.md
└── README.md
```

## Migration Note

As of 2026-03-06, the persona system was flattened:

- Old path: `personas/goals/<goal-name>/1.0.0/GOAL.md`
- New path: `goals/<goal-name>.md`

Semantic-versioning folders were removed. Reference goal files directly by name.

## Usage

In YAML configs:

```yaml
tool_variables:
  goalPath: "goals/video-ad-evaluation.md"
```

In code:

```javascript
const goal = fs.readFileSync('goals/video-ad-evaluation.md', 'utf8');
```

## Available Goals

- `video-ad-evaluation.md` — Evaluate video ad retention and engagement
- `audio-evaluation.md` — Evaluate audio content quality and engagement
- `image-evaluation.md` — Evaluate image content effectiveness
