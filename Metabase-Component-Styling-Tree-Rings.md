# Metabase Component Styling Tree Rings

## classic / global CSS with BEM style selectors (deprecated)

```css
.Button.Button--primary {
  color: -var(--color-brand);
}
```

## atomic / utility CSS (still used)

```css
.text-brand {
  color: -var(--color-brand);
}
```

## CSS modules (deprecated)

```css
:local(.primary) {
  color: -var(--color-brand);
}
```

## Styled Components

```javascript
import styled from "styled-components";

const Foo = styled.div`
  color: ${props => props.color}
`;
```

## Styled Components + styled-system

e.x.

```javascript
import styled from "styled-components";
import { color } from "styled-system";

const Foo = styled.div`
  ${color}
`;
```