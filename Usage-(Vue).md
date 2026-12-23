## Plugin
Both plugins take options, which become the toast defaults (see [Options](Options)).

### Vue 2
In your `app.js`
```javascript
import Vue from 'vue'
import vueToast from '@dmuy/toast/vue-toast'

Vue.use(vueToast)
// or with default options
Vue.use(vueToast, { position: 'top center' })
```

### Vue 3
In your `app.js`
```javascript
import { createApp } from 'vue'
import vueToast from '@dmuy/toast/vue3-toast'

const app = createApp({
  /* root component options */
})

app.use(vueToast)
// or with default options
app.use(vueToast, { position: 'top center', dark: 'auto' })
```

The plugins import the stylesheet themselves, so you don't need to import `mdtoast.css`.

### Nuxt
In the `plugins` folder, create `mdtoast.js` and paste the Vue 2 script above.

In `nuxt.config.js`
```javascript
export default {
  plugins: [
    '@/plugins/mdtoast.js'
  ]
}
```

### Nuxt 3
Create a plugin file `plugins/mdtoast.client.js`.
```javascript
import vueToast from '@dmuy/toast/vue3-toast'

export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.vueApp.use(vueToast)
})
```
*Note: This method is not yet tested.*

## Usage
### Options API
In your components or pages, you can access `mdtoast()` as `this.$mdtoast()`
```javascript
export default {
  methods: {
    archive() {
      // default
      this.$mdtoast('Message archived')
      // with options
      this.$mdtoast('Message archived', { type: 'success' })
      // type shortcuts
      this.$mdtoast.success('Profile updated')
    }
  }
}
```

### Composition API
In your `<script setup>`
```javascript
import { useMdToast } from '@dmuy/toast/vue3-toast'

const mdtoast = useMdToast()

function archive() {
  mdtoast('Message archived', { interaction: true, actionText: 'Undo' })
}
```

`inject('mdtoast')` also works, as in v2:
```javascript
import { inject } from 'vue'

const mdtoast = inject('mdtoast')
```

### TypeScript
`this.$mdtoast` is typed in Vue 3 components, and `useMdToast()` returns the typed `mdtoast` function.
```typescript
import { useMdToast } from '@dmuy/toast/vue3-toast'
import type { ToastOptions } from '@dmuy/toast'

const mdtoast = useMdToast()
const options: ToastOptions = { position: 'top right' }

mdtoast('Saved', options)
```