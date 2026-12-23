Call `mdtoast()`:
```javascript
// creates and shows a toast with the default options
mdtoast('This is a toast message.')
```

## Initialize only
Store the toast in a variable to show it later:
```javascript
// init: true creates the toast without showing it
const myToast = mdtoast('This is a toast message.', { duration: 10000, init: true })

// shows the toast
myToast.show()

// hides it before its duration ends
myToast.hide()
```

## Types
```javascript
// Info
mdtoast('This is an info toast.', { type: mdtoast.INFO })        // or type: 'info'
mdtoast.info('This is an info toast.')

// Error
mdtoast('This is an error toast.', { type: mdtoast.ERROR })      // or type: 'error'
mdtoast.error('This is an error toast.')

// Warning
mdtoast('This is a warning toast.', { type: mdtoast.WARNING })   // or type: 'warning'
mdtoast.warning('This is a warning toast.')

// Success
mdtoast('This is a success toast.', { type: mdtoast.SUCCESS })   // or type: 'success'
mdtoast.success('This is a success toast.')
```

## Action
```javascript
// a toast with an action button stays until dismissed, unless 'interactionTimeout' is set
mdtoast('Message archived', {
  interaction: true,
  actionText: 'Undo',
  action(e) {
    // undo the archiving here...
    this.hide()  // 'this' is the toast
  }
})

// dismissed after 10 seconds if the action isn't clicked
mdtoast.error('Couldn\'t send the message', { interaction: true, actionText: 'Retry', interactionTimeout: 10000 })
```

## Position
```javascript
mdtoast('Saved', { position: 'top center' })
```
On screens narrower than 600px the toast spans the width of the screen, at the top or bottom.

## Dark mode
```javascript
mdtoast('Saved', { dark: true })    // always dark
mdtoast('Saved', { dark: 'auto' })  // follows the system color scheme
```

## Persistent toasts
```javascript
// stays until hide() is called or the user swipes it away
const toast = mdtoast('Uploading…', { duration: false })

// later
toast.hide()
```

## Modal toasts
```javascript
// blocks clicks on the rest of the page while shown; cannot be swiped away
mdtoast('Saving changes…', { modal: true, duration: false })
```

## Callbacks
```javascript
mdtoast('Profile updated', {
  callbacks: {
    shown() { console.log('shown', this) },
    hidden() { console.log('hidden', this) }
  }
})
```

## Defaults
```javascript
// applies to every toast created afterwards
mdtoast.defaults({ position: 'bottom center', dark: 'auto' })

// resets them
mdtoast.defaults({})
```

## TypeScript
```typescript
import mdtoast, { type MDToast, type ToastOptions } from '@dmuy/toast'

const options: ToastOptions = { interaction: true, actionText: 'Undo' }
const toast: MDToast = mdtoast('Message archived', options)
```

## Remember
Comment or remove the line shown below in the css file if you already have a link to the Roboto font.
```css
@import url('https://fonts.googleapis.com/css?family=Roboto:400,500&display=swap');
```