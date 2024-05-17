## 📦 Installation
To install [Darkify] in your project, you can use npm or any other package manager:
```bash
npm install darkify-js
```
## ⚙️ Setup
Create a button with any ID
```html
<button type="button" id="element">Toggle theme</button>
```
In your main.js file set some [options]
```js
// main.js
import Darkify from "darkify-js"

const options = {}

var darkMode = new Darkify("#element", options)
```
## Options
### autoMatchTheme
Boolean\
Automatically select the default system theme
### useLocalStorage
Boolean\
Use local storage\
Stores data that persists beyond the current browser session
### useSessionStorage
Boolean\
Use session storage\
Stores data that is only needed during the current browser session
### useColorScheme
String[]\
Defines the color of the browser navigation bar on mobile devices to match the theme of your website\
Only two values accepted: ["#ffffff", "#000000"]

[Darkify]: https://npm.im/darkify-js/
[options]: #Options