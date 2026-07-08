---
title: Uni-app 跨端开发
aliases:
  - Uni-app
  - uniapp
  - 跨端
  - 跨平台
status: draft
source: [[../raw/Front-end/Uni-app.md]]
tags:
  - domain/frontend
  - concept/uni-app
---

## 核心内容

### 关键差异：不支持 `$attrs`
Uni-app 中无法使用 Vue 的 `$attrs` 自动透传属性，需**手动绑定**：

```vue
<!-- 父组件 -->
<father v-model="value" :attrs="attrs" />

<!-- 子组件 -->
<script setup lang="ts">
const props = withDefaults(defineProps<{
  modelValue: string
  attrs: Object
}>(), {
  modelValue: '',
  attrs: () => ({})
});
const emit = defineEmits(['update:modelValue']);
const value = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
});
</script>
```

### 与 Vue3 的差异点
| Vue3 | Uni-app |
|------|---------|
| `$attrs` 自动透传 | ❌ 需手动传递 |
| 标准 DOM API | 部分受限（跨平台兼容） |
| `v-model` 完整支持 | ✅ 支持，但需注意平台差异 |

## 引用来源
- [[../raw/Front-end/Uni-app.md]]

## 关联笔记
- [[frontend/vue3]] — Uni-app 基于 Vue3 组合式 API
- [[frontend/weapp]] — 微信小程序原生开发 vs Uni-app 跨端开发

## 待补充/疑问
- Uni-app 条件编译（`#ifdef` / `#ifndef`）
- 各端 API 差异对照表
- 源素材极少（仅 31 行），需补充更多实践内容
