## NPM
Install via npm:
```
npm i @dmuy/toast
```

Include in your app:
```javascript
import '@dmuy/toast/dist/mdtoast.css'
import mdtoast from '@dmuy/toast'
```

The package has an ES module build for bundlers and a UMD build for `require()` and `<script>` tags. Bundlers pick the right one automatically.

### TypeScript
Type definitions are included; no `@types` package is needed.
```typescript
import mdtoast, { type MDToast, type ToastOptions } from '@dmuy/toast'
```

## CDN
Use the following if you don't want to host the `js` and `css` files:
### [UNPKG](https://unpkg.com/)
```
https://unpkg.com/@dmuy/toast@{version}/dist/mdtoast.css
https://unpkg.com/@dmuy/toast@{version}/dist/mdtoast.js
```
### [jsDelivr](https://www.jsdelivr.com/features#gh)
```
https://cdn.jsdelivr.net/gh/dmuy/Material-Toast@{version}/dist/mdtoast.css
https://cdn.jsdelivr.net/gh/dmuy/Material-Toast@{version}/dist/mdtoast.js
```
For production, use the minified version by adding `.min` to the file name (i.e. `mdtoast.min.js`)

***Note: Replace `{version}` with the version you want to use.***

## Local Copy
Copy `mdtoast.css` and `mdtoast.js` (or the minified versions `*.min.js` and `*.min.css`) in the `dist` folder and include in your app:
```html
<link rel="stylesheet" href="{path-to}/mdtoast.css">
<script src="{path-to}/mdtoast.js"></script>
```
***Note: Replace `{path-to}` with the absolute or relative path to where you copied the css and js files.***

The script adds a global `mdtoast` function.

## Browser support
Current versions of Chrome, Edge, Firefox and Safari. Internet Explorer is not supported (use v2).