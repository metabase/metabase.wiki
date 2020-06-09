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

```javascript
const Foo = () =>
  <div className="text-brand" />
```


## inline style (discouraged)

```javascript
const Foo = ({ color ) =>
  <div style={{ color: color }} />
```

## CSS modules (deprecated)

```css
:local(.primary) {
  color: -var(--color-brand);
}
```

```javascript
import style from "./Foo.css";

const Foo = () =>
  <div className={style.primary} />
```

## [Styled Components](https://styled-components.com/)

```javascript
import styled from "styled-components";

const FooWrapper = styled.div`
  color: ${props => props.color}
`;

const Bar = ({ color }) =>
  <Foo color={color} />
```

## Styled Components + [styled-system](https://styled-system.com/)

e.x.

```javascript
import styled from "styled-components";
import { color } from "styled-system";

const Foo = styled.div`
  ${color}
`;

const Bar = ({ color }) =>
  <Foo color={color} />
```