## Welcome to darkify-js wiki!
[Darkify] is a lightweight library designed to implement dark mode on any website with minimal configuration.

### 📦 Installation
To install `darkify-js` in your project, you can use npm or any other package manager:
```bash
npm install darkify-js
```

### ⚙️ Setup
Create a button with any ID
```html
<button id="darkify-toggle-btn" type="button">Toggle theme</button>
```

In your main.js file set some [options]
```js
// main.js
import Darkify from "darkify-js"

const options = {
  autoMatchTheme: true,
};

// autoMatchTheme: default is true
// useLocalStorage: default is true
// useSessionStorage: default is false
// useColorScheme: default is ['#ffffff', '#000000']

var darkMode = new Darkify("#darkify-toggle-btn", options)
```

You have full control over css. [See tailwindcss implementation](usage)
```css
:root {
  --background: #fff;
  --foreground: #000;
}

:root:where([data-theme="dark"]) {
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
|useLocalStorage|Boolean|Use local storage (Stores data that persists beyond the current browser session)|
|useSessionStorage|Boolean|Use session storage (Stores data that is only needed during the current browser session)|
|useColorScheme|String[]|Defines the color of the browser navigation bar on mobile devices to match the theme of your website|

## Examples
- [Vite (Vanilla)]
- [Vite (React)]

## Community articles
- [cssscript.com/minimal-automatic-dark-mode]
- [breakdance4fun.supadezign.com/how-to-create-a-dark-mode-toggle-in-breakdance/]

[Darkify]: https://npm.im/darkify-js
[options]: #options
[usage]: https://github.com/emrocode/darkify-js/wiki/Usage
[Vite (Vanilla)]: https://stackblitz.com/edit/demo-darkifyjs1?file=index.js
[Vite (React)]: https://stackblitz.com/edit/demo-darkifyjs2?file=src%2Fmain.tsx
[cssscript.com/minimal-automatic-dark-mode]: https://www.cssscript.com/minimal-automatic-dark-mode/
[breakdance4fun.supadezign.com/how-to-create-a-dark-mode-toggle-in-breakdance/]: https://breakdance4fun.supadezign.com/how-to-create-a-dark-mode-toggle-in-breakdance/