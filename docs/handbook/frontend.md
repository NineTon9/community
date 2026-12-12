# Frontend

Frontend work shapes the interfaces people use to understand and interact with a product. Adapt these principles to the actual product and its documented technology stack.

## User experience

- Start from user needs, tasks, content, and constraints.
- Provide semantic structure, keyboard access, visible focus, and meaningful labels.
- Maintain readable contrast, responsive layouts, and usable error and empty states.
- Respect reduced-motion preferences and avoid relying on color, sound, or motion alone.
- Give clear feedback for loading, success, failure, and destructive actions.

## Implementation

- Reuse established components and patterns where they fit; avoid needless abstraction.
- Keep UI state and data flow understandable; distinguish transient interface state from persisted data.
- Validate and safely render external or user-provided data.
- Consider slow networks, small screens, and failure to load optional resources.
- Measure before optimizing and avoid shipping unnecessary assets or dependencies.

## Verification

Review layouts at relevant viewport sizes, navigate with a keyboard, inspect important accessibility semantics, and test key interactions and error states. Document known browser or platform constraints where applicable.
