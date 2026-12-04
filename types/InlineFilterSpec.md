# InlineFilterSpec

A field of the inline filter row. pill (default): opens the options. chips: "All" plus one chip per option


## Definition

```tsx
export interface InlineFilterSpec {
    /** Name of a `formFields` select field */
    name: string,
    /** How the field shows in the row. Default 'pill' */
    display?: 'pill' | 'chips',
}
```

## Usage

```tsx
import { InlineFilterSpec } from 'uxp/components';
```

