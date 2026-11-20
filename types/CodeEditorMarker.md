# CodeEditorMarker


A problem the host marks in the code. Shown as a squiggle with a hover message.


## Definition

```tsx
export interface CodeEditorMarker {
    /** Start offset in `value` (characters). */
    start: number;
    /** End offset in `value` (characters). */
    end: number;
    severity: 'error' | 'warning';
    message: string;
}
```

## Usage

```tsx
import { CodeEditorMarker } from 'uxp/components';
```

