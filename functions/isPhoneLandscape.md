# isPhoneLandscape

True when a phone is held sideways. It reads the screen, not the page: an open keyboard on
Android makes the page wider than tall in portrait, and must not count as landscape.
A phone here is a screen whose short side is under 480px, so tablets never match.



## Installation

```tsx
import { isPhoneLandscape } from 'uxp/components';
```

## Signature

```tsx
function isPhoneLandscape(): boolean
```

