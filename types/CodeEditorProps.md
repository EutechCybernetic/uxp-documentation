# CodeEditorProps


Props for the CodeEditor component.


## Definition

```tsx
export interface CodeEditorProps extends InputSizeProps, InputStateProps {
    /**
     * Current editor value
     * @example "function total(items) {\n    return items.reduce((sum, item) => sum + item.value, 0);\n}\n"
     */
    value: string;
    /** Callback when the content changes */
    onChange: (value: string) => void;
    /**
     * Syntax highlighting language. Defaults to 'text'.
     * @example "javascript"
     */
    language?: CodeEditorLanguage;
    /** Callback on editor focus */
    onFocus?: () => void;
    /** Callback on editor blur, receives current value */
    onBlur?: (value: string) => void;
    /** Additional CSS class names */
    className?: string;
    /** Placeholder text shown when the editor is empty */
    placeholder?: string;
    /** Show line numbers in the gutter. Defaults to false. */
    lineNumbers?: boolean;
    /** Spaces per indent level. Defaults to 4. */
    indentUnit?: number;
    /** Editor font size in px. Defaults to 15. */
    fontSize?: number;
    /** Extra TypeScript .d.ts content to register for autocomplete (JS/TS only). */
    extraLibs?: { content: string; filename: string }[];
    /** Drop browser/DOM globals (console, window, document, …); keep ES globals + extraLibs. JS/TS only. */
    noBrowserGlobals?: boolean;
    /** Grow to fit content with no internal scrolling. Do not combine with a fixed `height`. */
    autoHeight?: boolean;
    /** Hide the toolbar completely. */
    hideToolbar?: boolean;
    /** Show the toolbar as icon-only buttons (no text labels). */
    compactToolbar?: boolean;
    /**
     * Diagnostics mode for `language="javascript"` (other languages unaffected).
     * - 'curated' (default): syntax errors plus a curated set of semantic errors —
     *   undefined identifiers, and unknown members on types declared via `extraLibs`
     *   or on bare primitives. Generic TypeScript type-noise (assignability,
     *   argument types, operators, inferred object shapes) is suppressed.
     * - 'all': Monaco's full TypeScript semantic validation.
     * - 'off': syntax and semantic validation disabled.
     */
    jsDiagnostics?: 'curated' | 'all' | 'off';
    /**
     * Problems to mark in the code, as squiggles with hover messages.
     * Independent of `jsDiagnostics`.
     * @example [{ start: 0, end: 5, severity: 'warning', message: 'Check this' }]
     */
    markers?: CodeEditorMarker[];
}
```

## Usage

```tsx
import { CodeEditorProps } from 'uxp/components';
```

## Related Types

- [InputSizeProps](../types/InputSizeProps.md)
- [InputStateProps](../types/InputStateProps.md)
- [CodeEditorLanguage](../types/CodeEditorLanguage.md)
- [CodeEditorMarker](../types/CodeEditorMarker.md)

