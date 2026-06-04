## 🌚 Welcome to Umbra wiki!
[Umbra] is a lightweight library designed to implement dark mode on any website with __minimal__ configuration.

### 🚀 Easy usage via CDN
```html
<script src="https://unpkg.com/@emrocode/umbra@1.0.0/dist/umbra.umd.js"></script>
<script type="text/javascript">
  var umbra = new Umbra('button');
  console.info(umbra);
</script>
```


### 📦 Installation
To install `umbra` in your project, you can use npm or any other package manager:
```bash
npm install @emrocode/umbra
```

### ⚙️ Setup
Create a button with any ID
```html
<button id="element" type="button">Toggle theme</button>
```

In your main.js file set some [options]
```js
// main.js
import Umbra from '@emrocode/umbra'

const options = {
  autoMatchTheme: true,
  // useColorScheme: ['#ffffff', '#000000'],
  // useStorage: 'local',
  // usePlugins: []
};

var umbra = new Umbra('#element', options)
```

You have __full control__ over css
```css
:root {
  --background: #fff;
  --foreground: #000;
}

:root:where([data-theme='dark']) {
  --background: #000;
  --foreground: #fff;
}

html,
body {
  background-color: var(--background);
  color: var(--foreground);
}
```

## Options
|Option|Type|Description|
|:-----|:---|:----------|
|autoMatchTheme|Boolean|Automatically select the default system theme|
|useColorScheme|[string, string?]|Defines the color of the browser navigation bar on mobile devices to match the theme of your website|
|useStorage|'local'|Use local storage (Stores data that persists beyond the current browser session)|
|useStorage|'session'|Use session storage (Stores data that is only needed during the current browser session)|
|usePlugins|-|See [plugins] docs|

## Examples
- [HTML/CSS]
- [Vite/Vanilla] &rarr; [Live]
- [Vite/React]

## Community articles
- [cssscript.com/minimal-automatic-dark-mode]
- [breakdance4fun.supadezign.com/how-to-create-a-dark-mode-toggle-in-breakdance/]

[Umbra]: https://npm.im/@emrocode/umbra
[options]: #options
[plugins]: /emrocode/umbra/wiki/plugins
[HTML/CSS]: https://stackblitz.com/edit/umbra-demo0?file=index.html
[Vite/Vanilla]: https://stackblitz.com/edit/demo-umbra1?file=index.js
[Live]: https://umbra-demo-l9tt.bolt.host/
[Vite/React]: https://stackblitz.com/edit/demo-umbra2?file=src%2Fmain.tsx
[cssscript.com/minimal-automatic-dark-mode]: https://www.cssscript.com/minimal-automatic-dark-mode/
[breakdance4fun.supadezign.com/how-to-create-a-dark-mode-toggle-in-breakdance/]: https://breakdance4fun.supadezign.com/how-to-create-a-dark-mode-toggle-in-breakdance/