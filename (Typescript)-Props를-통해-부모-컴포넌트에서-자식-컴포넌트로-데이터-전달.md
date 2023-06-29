간단하게 클릭시 count가 상승하는 컴포넌트에게 title을 전달하는 예제 버튼을 만들어보자

#### 부모 컴포넌트
```vue
<script lang="ts">
import IncreaseButton from '../components/IncreaseButton.vue'

export default {
  components: {
    IncreaseButton
  }
}
</script>

<template>
  <div class="about">
    <h1>This is an about page</h1>
    <IncreaseButton title="First" />
    <IncreaseButton title="Second" />
    <IncreaseButton title="Third" />
    <IncreaseButton title="Fourth" />
    <IncreaseButton title="Fifth" />
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
```

#### 자식 컴포넌트

```vue
<template>
  <button @click="increment">{{ title }}: {{ count }}</button>
</template>

<script setup lang="ts">
import { ref } from 'vue'

defineProps<{
  title: string
}>()

const count = ref(0)
function increment() {
  count.value++
}
</script>

<style scoped></style>

```

{title}: {count} 텍스트가 담긴 버튼이 여러개 만들어졌다.
![image](https://github.com/Aierse/vue-Practice/assets/68111814/2ad0ae87-25aa-43a2-9455-d803b29150c0)

