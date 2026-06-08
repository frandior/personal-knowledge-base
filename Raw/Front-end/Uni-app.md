### 1.uni-app 不支持 attrs

> 手动绑定

```html
// 父组件
<father
  v-model="value" 
  :attrs="attrs"
/>
```

```typescript
<script setup lang='ts'>
import  { computed } from 'vue'

const props = withDefaults(defineProps<{ modelValue: string, attrs: Object}>(),{
    modelValue: "",
    attrs: ()=>({})
})

const  emits = defineEmits(['update:modelValue']);
const value = computed({
  get: () => props.modelValue,
  set: (val) => {
    emits('update:modelValue', val)
  }
})
```

