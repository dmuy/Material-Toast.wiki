Calling `mdtoast()` returns the toast object (`MDToast`):
```javascript
mdtoast(
  message,   // string; accepts HTML
  [options]  // optional; toast options (explained below)
)
```

The message is HTML; escape any user-provided text you put in it.

## Options
| Option      | Default      | Description  |
| ----------- |--------------|--------------|
| init        | `false`      | Determines if toast is initialize-only (the toast will not show unless `show()` is called). |
| duration    | `5000`       | Display duration (in milliseconds). `0`, `false` or `null` keeps the toast until `hide()` is called. |
| type        | `'default'`  | Type of toast: `'default'`, `'info'`, `'warning'`, `'success'` or `'error'`. The constants `mdtoast.INFO`, `mdtoast.WARNING`, `mdtoast.SUCCESS` and `mdtoast.ERROR` hold the same values. |
| position    | `'bottom left'` | Position of the toast on larger screens: `'top left'`, `'top center'`, `'top right'`, `'bottom left'`, `'bottom center'` or `'bottom right'`. Smaller screens (under 600px) keep only top or bottom, and the toast spans the width of the screen. |
| modal       | `false`      | Disables pointer events on the rest of the page while the toast is shown. Modal toasts cannot be swiped away. |
| interaction | `false`      | Shows an action button. The toast then stays until it is dismissed, unless `interactionTimeout` is set. |
| interactionTimeout | `null` | Display duration (in milliseconds) of a toast with an action button. Replaces `duration` when `interaction` is `true`. |
| actionText  | `'OK'`       | Text of the action button (e.g. `'Undo'`). |
| action      | `hide()`     | Called when the action button is clicked. `this` is the toast and the argument is the click event. The default hides the toast. |
| dark        | `false`      | Dark mode: uses the Material 3 dark palette, so the default toast turns light. `'auto'` follows the system color scheme. |
| callbacks   | `null`       | Callback functions (see below). |

## Callback functions
```javascript
callbacks: {
  // after the toast is shown (when its enter animation ends); 'this' is the toast
  shown() {},
  // after the toast is hidden and removed from the page; 'this' is the toast
  hidden() {}
}
```

## Defaults
`mdtoast.defaults()` sets options for every toast created afterwards. Calling it again replaces the previous defaults, and `mdtoast.defaults({})` resets them.
```javascript
mdtoast.defaults({ position: 'top center', dark: 'auto' })
```

## Toast object
| Member | Description |
| ------ | ----------- |
| `show([callback])` | Shows the toast. A toast on screen is hidden first; `callback` runs after the toast is shown. |
| `hide([callback])` | Hides the toast and removes it from the page; `callback` runs after it is hidden. Calling it on a hidden toast does nothing. |
| `message` | The message. |
| `options` | The options, with the defaults filled in. |
| `toast` | The toast element. |

## Behavior
* Only one toast is shown at a time: showing a toast hides the one on screen first.
* A toast that is not `modal` can be swiped (dragged sideways) to dismiss it. A short drag snaps back and restarts the display duration.
* Toasts are announced by screen readers (`role="status"`, or `role="alert"` for error toasts) without taking focus.
* Animations are reduced to a fade when the system asks for reduced motion.

## Styling
Colors and sizes are CSS custom properties on `.mdtoast`; override them to restyle the toast:
```css
.mdtoast {
  --mdt-container: #322f35;     /* background */
  --mdt-on-container: #f5eff7;  /* text */
  --mdt-action: #d0bcff;        /* action button */
  --mdt-radius: 4px;            /* corner radius */
  --mdt-offset: 24px;           /* distance from the screen edges */
}
```
Types and dark mode set their own colors through the classes `mdt--info`, `mdt--warning`, `mdt--success`, `mdt--error`, `mdt--dark` and `mdt--dark-auto`.