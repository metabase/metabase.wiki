Here's a quick run down on how to modify a component so its strings will be available for translation.

Here's an example React component that has yet to be translated.

```jsx
class TranslateMe extends Component {
  render () {
    const { name } = this.props
    return (
       <div>
         <h1>Greetings translator!</h1>
         <p>Thanks for helping translate Metabase {{name}}</p>
       </div>
    )
  }
}
```

To make sure the strings are added to the inventory of strings to be translated, we need to add tags. That same component when prepared for translation now looks like this.

```jsx
class TranslateMe extends Component {
  render () {
    const { name } = this.props
    return (
       <div>
         <h1>{t`Greetings translator!`}</h1>
         <p>{t`Thanks for helping translate Metabase ${name}`}</p>
       </div>
    )
  }
}
```

You'll note we didn't have to explicitly import `t`. It's available as a global so that it can be used in any `.js` or `.jsx` file.

The concept is almost exactly the same when the strings you need to translate live in a data structure instead of inside a JSX tag.

This:
```js
const stringsToTranslate = [
  { greeting: 'Hello' },
  { greeting: 'Hi' },
  { greeting: 'Nice to meet you' },
]
```
Becomes:
```js
const stringsToTranslate = [
  { greeting: t`Hello` },
  { greeting: t`Hi` },
  { greeting: t`Nice to meet you` },
]
```

One subtle but important thing to note is that in the conversion we're no longer using `'` and instead we're using es2015 template literals (`).  

That's all there is to it. Thanks for being interested in contributing to Metabase. If you need further guidance we recommend you look at existing translated components in the source code for examples.
