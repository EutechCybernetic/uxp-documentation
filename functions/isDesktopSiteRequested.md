# isDesktopSiteRequested

True when someone asked their phone browser for the desktop site (Chrome "Desktop site",
Safari "Request Desktop Website"). The browser then sends a desktop user agent and lays the
page out wider than the phone, so the size rule alone would still pick the phone layout.
A phone here is a touch screen whose short side is under 600px, so tablets keep their layout.



## Installation

```tsx
import { isDesktopSiteRequested } from 'uxp/components';
```

## Signature

```tsx
function isDesktopSiteRequested(): boolean
```

