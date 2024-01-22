## Here a tip when using google fonts in your frontend projects
Testing wiki.
```typescript
let cache: string = '';
fetch('https://fonts.googleapis.com/css2?family=Crimson+Pro&display=swap')
  .then(res => res.text())
  .then(css => {
    console.log(css);
    cache += css;
  }
)
```