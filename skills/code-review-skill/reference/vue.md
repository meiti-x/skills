# Vue 3 Code Review Guide

> Vue 3 Composition API code review guide covering the reactivity system, Props/Emits, Watchers, Composables, Vue 3.5 new features, and related core topics.

## Table of Contents

- [Reactivity System](#reactivity-system)
- [Props & Emits](#props--emits)
- [Vue 3.5 New Features](#vue-35-new-features)
- [Watchers](#watchers)
- [Template Best Practices](#template-best-practices)
- [Composables](#composables)
- [Performance Optimization](#performance-optimization)
- [Review Checklist](#review-checklist)

---

## Reactivity System

### Choosing ref vs reactive

```vue
<!-- ✅ Use ref for primitives -->
<script setup lang="ts">
const count = ref(0)
const name = ref('Vue')

// ref requires .value access
count.value++
</script>

<!-- ✅ Use reactive for objects/arrays (optional) -->
<script setup lang="ts">
const state = reactive({
  user: null,
  loading: false,
  error: null
})

// reactive is accessed directly
state.loading = true
</script>

<!-- 💡 Modern best practice: use ref everywhere for consistency -->
<script setup lang="ts">
const user = ref<User | null>(null)
const loading = ref(false)
const error = ref<Error | null>(null)
</script>
```

### Destructuring reactive objects

```vue
<!-- ❌ Destructuring reactive loses reactivity -->
<script setup lang="ts">
const state = reactive({ count: 0, name: 'Vue' })
const { count, name } = state  // Reactivity lost!
</script>

<!-- ✅ Use toRefs to keep reactivity -->
<script setup lang="ts">
const state = reactive({ count: 0, name: 'Vue' })
const { count, name } = toRefs(state)  // Reactivity preserved
// Or just use ref directly
const count = ref(0)
const name = ref('Vue')
</script>
```

### Side effects in computed

```vue
<!-- ❌ Side effects inside computed -->
<script setup lang="ts">
const fullName = computed(() => {
  console.log('Computing...')  // Side effect!
  otherRef.value = 'changed'   // Mutating other state!
  return `${firstName.value} ${lastName.value}`
})
</script>

<!-- ✅ computed is only for derived state -->
<script setup lang="ts">
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})
// Put side effects in watch or event handlers
watch(fullName, (name) => {
  console.log('Name changed:', name)
})
</script>
```

### shallowRef optimization

```vue
<!-- ❌ Using ref on large objects triggers deep conversion -->
<script setup lang="ts">
const largeData = ref(hugeNestedObject)  // Deep reactivity — high performance cost
</script>

<!-- ✅ Use shallowRef to avoid deep conversion -->
<script setup lang="ts">
const largeData = shallowRef(hugeNestedObject)

// Only whole replacement triggers updates
function updateData(newData) {
  largeData.value = newData  // ✅ Triggers update
}

// ❌ Mutating nested properties does not trigger updates
// largeData.value.nested.prop = 'new'

// Use triggerRef when you need to force an update
import { triggerRef } from 'vue'
largeData.value.nested.prop = 'new'
triggerRef(largeData)
</script>
```

---

## Props & Emits

### Mutating props directly

```vue
<!-- ❌ Mutating props directly -->
<script setup lang="ts">
const props = defineProps<{ user: User }>()
props.user.name = 'New Name'  // Never mutate props directly!
</script>

<!-- ✅ Use emit to notify the parent to update -->
<script setup lang="ts">
const props = defineProps<{ user: User }>()
const emit = defineEmits<{
  update: [name: string]
}>()
const updateName = (name: string) => emit('update', name)
</script>
```

### defineProps type declarations

```vue
<!-- ❌ defineProps missing type declarations -->
<script setup lang="ts">
const props = defineProps(['title', 'count'])  // No type checking
</script>

<!-- ✅ Use type declarations + withDefaults -->
<script setup lang="ts">
interface Props {
  title: string
  count?: number
  items?: string[]
}
const props = withDefaults(defineProps<Props>(), {
  count: 0,
  items: () => []  // Object/array defaults need a factory function
})
</script>
```

### Type-safe defineEmits

```vue
<!-- ❌ defineEmits missing types -->
<script setup lang="ts">
const emit = defineEmits(['update', 'delete'])  // No type checking
emit('update', someValue)  // Argument types are unsafe
</script>

<!-- ✅ Full type definitions -->
<script setup lang="ts">
const emit = defineEmits<{
  update: [id: number, value: string]
  delete: [id: number]
  'custom-event': [payload: CustomPayload]
}>()

// Now you get full type checking
emit('update', 1, 'new value')  // ✅
emit('update', 'wrong')  // ❌ TypeScript error
</script>
```

---

## Vue 3.5 New Features

### Reactive Props Destructure (3.5+)

```vue
<!-- Before Vue 3.5: destructuring lost reactivity -->
<script setup lang="ts">
const props = defineProps<{ count: number }>()
// Needed props.count or toRefs
</script>

<!-- ✅ Vue 3.5+: destructuring keeps reactivity -->
<script setup lang="ts">
const { count, name = 'default' } = defineProps<{
  count: number
  name?: string
}>()

// count and name stay reactive automatically!
// Use them directly in templates and watch
watch(() => count, (newCount) => {
  console.log('Count changed:', newCount)
})
</script>

<!-- ✅ With default values -->
<script setup lang="ts">
const {
  title,
  count = 0,
  items = () => []  // Function as default (objects/arrays)
} = defineProps<{
  title: string
  count?: number
  items?: () => string[]
}>()
</script>
```

### defineModel (3.4+)

```vue
<!-- ❌ Traditional v-model implementation: verbose -->
<script setup lang="ts">
const props = defineProps<{ modelValue: string }>()
const emit = defineEmits<{ 'update:modelValue': [value: string] }>()

// Need computed for two-way binding
const value = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
})
</script>

<!-- ✅ defineModel: concise v-model implementation -->
<script setup lang="ts">
// Automatically handles props and emit
const model = defineModel<string>()

// Use directly
model.value = 'new value'  // Automatically emits
</script>
<template>
  <input v-model="model" />
</template>

<!-- ✅ Named v-model -->
<script setup lang="ts">
// Implementation of v-model:title
const title = defineModel<string>('title')

// With defaults and options
const count = defineModel<number>('count', {
  default: 0,
  required: false
})
</script>

<!-- ✅ Multiple v-models -->
<script setup lang="ts">
const firstName = defineModel<string>('firstName')
const lastName = defineModel<string>('lastName')
</script>
<template>
  <!-- Parent usage: <MyInput v-model:first-name="first" v-model:last-name="last" /> -->
</template>

<!-- ✅ v-model modifiers -->
<script setup lang="ts">
const [model, modifiers] = defineModel<string>()

// Check modifiers
if (modifiers.capitalize) {
  // Handle .capitalize modifier
}
</script>
```

### useTemplateRef (3.5+)

```vue
<!-- Traditional approach: ref attribute matches the variable name -->
<script setup lang="ts">
const inputRef = ref<HTMLInputElement | null>(null)
</script>
<template>
  <input ref="inputRef" />
</template>

<!-- ✅ useTemplateRef: clearer template refs -->
<script setup lang="ts">
import { useTemplateRef } from 'vue'

const input = useTemplateRef<HTMLInputElement>('my-input')

onMounted(() => {
  input.value?.focus()
})
</script>
<template>
  <input ref="my-input" />
</template>

<!-- ✅ Dynamic ref -->
<script setup lang="ts">
const refKey = ref('input-a')
const dynamicInput = useTemplateRef<HTMLInputElement>(refKey)
</script>
```

### useId (3.5+)

```vue
<!-- ❌ Manually generated IDs can collide -->
<script setup lang="ts">
const id = `input-${Math.random()}`  // SSR-inconsistent!
</script>

<!-- ✅ useId: SSR-safe unique IDs -->
<script setup lang="ts">
import { useId } from 'vue'

const id = useId()  // e.g. 'v-0'
</script>
<template>
  <label :for="id">Name</label>
  <input :id="id" />
</template>

<!-- ✅ Use in form components -->
<script setup lang="ts">
const inputId = useId()
const errorId = useId()
</script>
<template>
  <label :for="inputId">Email</label>
  <input
    :id="inputId"
    :aria-describedby="errorId"
  />
  <span :id="errorId" class="error">{{ error }}</span>
</template>
```

### onWatcherCleanup (3.5+)

```vue
<!-- Traditional approach: watch third argument -->
<script setup lang="ts">
watch(source, async (value, oldValue, onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())
  // ...
})
</script>

<!-- ✅ onWatcherCleanup: more flexible cleanup -->
<script setup lang="ts">
import { onWatcherCleanup } from 'vue'

watch(source, async (value) => {
  const controller = new AbortController()
  onWatcherCleanup(() => controller.abort())

  // Can be called anywhere, not only at the start of the callback
  if (someCondition) {
    const anotherResource = createResource()
    onWatcherCleanup(() => anotherResource.dispose())
  }

  await fetchData(value, controller.signal)
})
</script>
```

### Deferred Teleport (3.5+)

```vue
<!-- ❌ Teleport target must exist at mount time -->
<template>
  <Teleport to="#modal-container">
    <!-- Errors if #modal-container does not exist -->
  </Teleport>
</template>

<!-- ✅ defer attribute delays mounting -->
<template>
  <Teleport to="#modal-container" defer>
    <!-- Waits until the target element exists before mounting -->
    <Modal />
  </Teleport>
</template>
```

---

## Watchers

### watch vs watchEffect

```vue
<script setup lang="ts">
// ✅ watch: explicitly declare dependencies, lazy by default
watch(
  () => props.userId,
  async (userId) => {
    user.value = await fetchUser(userId)
  }
)

// ✅ watchEffect: auto-tracks dependencies, runs immediately
watchEffect(async () => {
  // Automatically tracks props.userId
  user.value = await fetchUser(props.userId)
})

// 💡 Selection guide:
// - Need the old value? Use watch
// - Need lazy execution? Use watch
// - Complex dependencies? Use watchEffect
</script>
```

### watch cleanup functions

```vue
<!-- ❌ watch missing cleanup — possible memory leaks -->
<script setup lang="ts">
watch(searchQuery, async (query) => {
  const controller = new AbortController()
  const data = await fetch(`/api/search?q=${query}`, {
    signal: controller.signal
  })
  results.value = await data.json()
  // If query changes quickly, old requests are never cancelled!
})
</script>

<!-- ✅ Use onCleanup to clean up side effects -->
<script setup lang="ts">
watch(searchQuery, async (query, _, onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())  // Cancel the previous request

  try {
    const data = await fetch(`/api/search?q=${query}`, {
      signal: controller.signal
    })
    results.value = await data.json()
  } catch (e) {
    if (e.name !== 'AbortError') throw e
  }
})
</script>
```

### watch options

```vue
<script setup lang="ts">
// ✅ immediate: run once immediately
watch(
  userId,
  async (id) => {
    user.value = await fetchUser(id)
  },
  { immediate: true }
)

// ✅ deep: deep watch (expensive — use carefully)
watch(
  state,
  (newState) => {
    console.log('State changed deeply')
  },
  { deep: true }
)

// ✅ flush: 'post': run after DOM updates
watch(
  source,
  () => {
    // Safe to access the updated DOM
    // nextTick is no longer needed
  },
  { flush: 'post' }
)

// ✅ once: true (Vue 3.4+): run only once
watch(
  source,
  (value) => {
    console.log('Runs only once:', value)
  },
  { once: true }
)
</script>
```

### Watching multiple sources

```vue
<script setup lang="ts">
// ✅ Watch multiple refs
watch(
  [firstName, lastName],
  ([newFirst, newLast], [oldFirst, oldLast]) => {
    console.log(`Name changed from ${oldFirst} ${oldLast} to ${newFirst} ${newLast}`)
  }
)

// ✅ Watch specific properties of a reactive object
watch(
  () => [state.count, state.name],
  ([count, name]) => {
    console.log(`count: ${count}, name: ${name}`)
  }
)
</script>
```

---

## Template Best Practices

### v-for keys

```vue
<!-- ❌ Using index as key in v-for -->
<template>
  <li v-for="(item, index) in items" :key="index">
    {{ item.name }}
  </li>
</template>

<!-- ✅ Use a unique identifier as key -->
<template>
  <li v-for="item in items" :key="item.id">
    {{ item.name }}
  </li>
</template>

<!-- ✅ Composite key (when there is no unique ID) -->
<template>
  <li v-for="(item, index) in items" :key="`${item.name}-${item.type}-${index}`">
    {{ item.name }}
  </li>
</template>
```

### v-if and v-for priority

```vue
<!-- ❌ Using v-if and v-for on the same element -->
<template>
  <li v-for="user in users" v-if="user.active" :key="user.id">
    {{ user.name }}
  </li>
</template>

<!-- ✅ Filter with computed -->
<script setup lang="ts">
const activeUsers = computed(() =>
  users.value.filter(user => user.active)
)
</script>
<template>
  <li v-for="user in activeUsers" :key="user.id">
    {{ user.name }}
  </li>
</template>

<!-- ✅ Or wrap with template -->
<template>
  <template v-for="user in users" :key="user.id">
    <li v-if="user.active">
      {{ user.name }}
    </li>
  </template>
</template>
```

### Event handling

```vue
<!-- ❌ Complex inline logic -->
<template>
  <button @click="items = items.filter(i => i.id !== item.id); count--">
    Delete
  </button>
</template>

<!-- ✅ Use a method -->
<script setup lang="ts">
const deleteItem = (id: number) => {
  items.value = items.value.filter(i => i.id !== id)
  count.value--
}
</script>
<template>
  <button @click="deleteItem(item.id)">Delete</button>
</template>

<!-- ✅ Event modifiers -->
<template>
  <!-- Prevent default -->
  <form @submit.prevent="handleSubmit">...</form>

  <!-- Stop propagation -->
  <button @click.stop="handleClick">...</button>

  <!-- Run only once -->
  <button @click.once="handleOnce">...</button>

  <!-- Keyboard modifiers -->
  <input @keyup.enter="submit" @keyup.esc="cancel" />
</template>
```

---

## Composables

### Composable design principles

```typescript
// ✅ Good composable design
export function useCounter(initialValue = 0) {
  const count = ref(initialValue)

  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = initialValue

  // Return reactive refs and methods
  return {
    count: readonly(count),  // Readonly to prevent external mutation
    increment,
    decrement,
    reset
  }
}

// ❌ Do not return .value
export function useBadCounter() {
  const count = ref(0)
  return {
    count: count.value  // ❌ Reactivity lost!
  }
}
```

### Passing props into a composable

```vue
<!-- ❌ Passing props into a composable loses reactivity -->
<script setup lang="ts">
const props = defineProps<{ userId: string }>()
const { user } = useUser(props.userId)  // Reactivity lost!
</script>

<!-- ✅ Use toRef or computed to keep reactivity -->
<script setup lang="ts">
const props = defineProps<{ userId: string }>()
const userIdRef = toRef(props, 'userId')
const { user } = useUser(userIdRef)  // Reactivity preserved
// Or use computed
const { user } = useUser(computed(() => props.userId))

// ✅ Vue 3.5+: use destructured props directly
const { userId } = defineProps<{ userId: string }>()
const { user } = useUser(() => userId)  // getter function
</script>
```

### Async composables

```typescript
// ✅ Async composable pattern
export function useFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref(false)

  const execute = async () => {
    loading.value = true
    error.value = null

    try {
      const response = await fetch(toValue(url))
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }
      data.value = await response.json()
    } catch (e) {
      error.value = e as Error
    } finally {
      loading.value = false
    }
  }

  // Auto-refetch when the URL is reactive
  watchEffect(() => {
    toValue(url)  // Track dependency
    execute()
  })

  return {
    data: readonly(data),
    error: readonly(error),
    loading: readonly(loading),
    refetch: execute
  }
}

// Usage
const { data, loading, error, refetch } = useFetch<User[]>('/api/users')
```

### Lifecycle and cleanup

```typescript
// ✅ Correctly handle lifecycle inside a composable
export function useEventListener(
  target: MaybeRefOrGetter<EventTarget>,
  event: string,
  handler: EventListener
) {
  // Add after mount
  onMounted(() => {
    toValue(target).addEventListener(event, handler)
  })

  // Remove on unmount
  onUnmounted(() => {
    toValue(target).removeEventListener(event, handler)
  })
}

// ✅ Use effectScope to manage side effects
export function useFeature() {
  const scope = effectScope()

  scope.run(() => {
    // All reactive effects live inside this scope
    const state = ref(0)
    watch(state, () => { /* ... */ })
    watchEffect(() => { /* ... */ })
  })

  // Clean up all effects
  onUnmounted(() => scope.stop())

  return { /* ... */ }
}
```

---

## Performance Optimization

### v-memo

```vue
<!-- ✅ v-memo: cache a subtree to avoid re-rendering -->
<template>
  <div v-for="item in list" :key="item.id" v-memo="[item.id === selected]">
    <!-- Re-renders only when item.id === selected changes -->
    <ExpensiveComponent :item="item" :selected="item.id === selected" />
  </div>
</template>

<!-- ✅ Combined with v-for -->
<template>
  <div
    v-for="item in list"
    :key="item.id"
    v-memo="[item.name, item.status]"
  >
    <!-- Re-renders only when name or status changes -->
  </div>
</template>
```

### defineAsyncComponent

```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

// ✅ Lazy-load components
const HeavyChart = defineAsyncComponent(() =>
  import('./components/HeavyChart.vue')
)

// ✅ With loading and error states
const AsyncModal = defineAsyncComponent({
  loader: () => import('./components/Modal.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,  // Delay showing loading (avoid flicker)
  timeout: 3000  // Timeout
})
</script>
```

### KeepAlive

```vue
<template>
  <!-- ✅ Cache dynamic components -->
  <KeepAlive>
    <component :is="currentTab" />
  </KeepAlive>

  <!-- ✅ Specify which components to cache -->
  <KeepAlive include="TabA,TabB">
    <component :is="currentTab" />
  </KeepAlive>

  <!-- ✅ Limit cache size -->
  <KeepAlive :max="10">
    <component :is="currentTab" />
  </KeepAlive>
</template>

<script setup lang="ts">
// KeepAlive component lifecycle hooks
onActivated(() => {
  // Component activated (restored from cache)
  refreshData()
})

onDeactivated(() => {
  // Component deactivated (entered cache)
  pauseTimers()
})
</script>
```

### Virtual lists

```vue
<!-- ✅ Use virtual scrolling for large lists -->
<script setup lang="ts">
import { useVirtualList } from '@vueuse/core'

const { list, containerProps, wrapperProps } = useVirtualList(
  items,
  { itemHeight: 50 }
)
</script>
<template>
  <div v-bind="containerProps" style="height: 400px; overflow: auto">
    <div v-bind="wrapperProps">
      <div v-for="item in list" :key="item.data.id" style="height: 50px">
        {{ item.data.name }}
      </div>
    </div>
  </div>
</template>
```

---

## Review Checklist

### Reactivity system
- [ ] ref for primitives, reactive for objects (or use ref everywhere)
- [ ] No destructuring of reactive objects (or used toRefs)
- [ ] Props passed into composables remain reactive
- [ ] shallowRef/shallowReactive used to optimize large objects
- [ ] No side effects inside computed

### Props & Emits
- [ ] defineProps uses TypeScript type declarations
- [ ] Complex defaults use withDefaults + factory functions
- [ ] defineEmits has full type definitions
- [ ] Props are not mutated directly
- [ ] Consider defineModel to simplify v-model (Vue 3.4+)

### Vue 3.5 new features (when applicable)
- [ ] Use Reactive Props Destructure to simplify props access
- [ ] Prefer useTemplateRef over matching ref attribute names
- [ ] Forms use useId for SSR-safe IDs
- [ ] Use onWatcherCleanup for complex cleanup logic

### Watchers
- [ ] watch/watchEffect have appropriate cleanup functions
- [ ] Async watchers handle race conditions
- [ ] flush: 'post' used for DOM-related watchers
- [ ] Avoid overusing watchers (prefer computed)
- [ ] Consider once: true for one-shot listeners

### Templates
- [ ] v-for uses unique, stable keys
- [ ] v-if and v-for are not on the same element
- [ ] Event handlers use methods instead of complex inline logic
- [ ] Large lists use virtual scrolling

### Composables
- [ ] Related logic extracted into composables
- [ ] Composables return reactive refs (not .value)
- [ ] Pure functions are not wrapped as composables
- [ ] Side effects cleaned up on component unmount
- [ ] effectScope used to manage complex side effects

### Performance
- [ ] Large components split into smaller ones
- [ ] defineAsyncComponent used for lazy loading
- [ ] Avoid unnecessary reactive conversions
- [ ] v-memo used for expensive list rendering
- [ ] KeepAlive used to cache dynamic components
