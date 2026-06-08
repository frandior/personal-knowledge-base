### 1.useTemplateRef
> 3.5
```vue
<tempalte>
    <h1 ref="title">标题</h1>
</tempalte>
<script setup lang="ts">
    import {useTemplateRef} from "vue";
    const t = useTemplateRef('title');
    t.value?.style.color = "#999";
</script>
```

### 2.reactive,ref

> 响应式数据

```typescript
interface Person {
	name:string;
	age:number;
}
const objRct = reactive<Person>({
  name: '树哥',
  age: 18
})
const objRef = ref<Person>({
  name: '树哥',
  age: 18
})
const replaceObj:Person = {
	name: '王哥',
  	age: 20
}
//赋值
objRef.value.name = replaceObj.name;
objRct.name = replaceObj.name;
//整体替换
objRef.value = replaceObj.name;
Object.assign(objRct,replaceObj );
```

### 3.toRef，toRefs

> 解构响应对象

```typescript
interface Person {
	name:string;
	age:number;
}
const obj:Person = reactive({
  name: '树哥',
  age: 18
})

const age = toRef(obj, 'age');
let { name, age } = toRefs(obj);
```

### 4 computed
```typescript

```
### 5. \:is

> 动态组件 使用component \:is

```typescript
<template>
  <component :is="comp"></component>
</template>
<script setup lang="ts">
import Child1 from "./Child1.vue";
import Child2 from "./Child2.vue";
defineOptions({
  components:{
    Child1,Child2
  }
})
const index=ref(0);
const comp=index.value>0?'Child1':'Child2'
</script>
```

### 6.watch

> 监控多个

```typescript
watch([a,b],(newVal,oldVal)=>{
    console.log(newVal,oldVal)
},{
    immediate:true
})
```

> 监听对象中的某个值

```typescript
watch(obj=>obj.key,(newVal,oldVal)=>{
    console.log(newVal,oldVal)
})
```

### 7.组件父子传参

> defineProps\&defineEmits

```typescript
import { PropType } from 'vue';
interface attrsI{
	class?: string | string[];
	alias?: string ;
}
interface ParamI {
	modelValue: string;
	attrs: attrsI;
}

//方式一 PropType 
const props = defineProps({
    modelValue: {
		type:String,
		required:true,
		default:""
	},
    attrs:{
		type:Object as PropType<attrsI>,
		default:()=>({})
	},
})
//方式二 withDefaults
const props = withDefaults(defineProps<ParamI>(),{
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

> v-model

```typescript
<father v-model="val"></father>
//方式一
@input="emits('update:modelValue', $event.target.value)"
defineProps(["modelValue"]);
const emits = defineEmits();

//方式二
const model = defineModel()
```

> 多个v-model:参数

```typescript
<father :v-model:title="val1" :v-model:content.trim="val2"></father>
//方式一
@input="emits('update:title', $event.target.value)"
@input="emits('update:content', $event.target.value)"
defineProps(["title", "content"]);
const emits = defineEmits(["update:title", "update:content"]);
//方式二
const title = defineModel('title');
//modifiers为修饰符 :v-model:content.trim
const [content,modifiers]= defineModel("content", {
  	type: String,
  	default: "",
	get(value){
		return modifiers.trim ? value.trim() : value;
	}
});
```

### 8.兄弟间传值

> mitt

```typescript
//utils/mitt.ts
import mitt, { Emitter } from "mitt";
const emitter: Emitter<MittType> = mitt<MittType>();
export default emitter;

//使用
import emitter from "@/utils/mitt.ts"
emitter.emit('fn',str);
emitter.on('fn',e=>{
    console.log(e.value)
})
```

> vue3-eventbus

```typescript
//main.ts
import eventBus from 'vue3-eventbus'
app.use(eventBus)

//使用
import bus from 'vue3-eventbus'
bus.emit('foo', { a: 'b' })
bus .on('fn',e=>{
    console.log(e.value)
})
```

### 9.Teleport

> 插入到指定元素下，先有容器才能使用teleport

```html
<teleport to=".class"></teleport>
<teleport to="#id"></teleport>
<teleport to="body"></teleport>
```

### 10.异步组件 defineAsyncComponent

> 简写

```typescript
const A = defineAsyncComponent(()=>import('@/component/A.vue')) 
```

> 全部

    const A = defineAsyncComponent({
        loader:()=>import('@/component/A.vue'),
        loadingComponent:loadingComponent,
        delay:200,
        errorComponent:errorComponent,
        timeout:3000
    })

### 11.Suspense

> 异步组件统一管理加载状态，同promise.all控制loading
> 嵌套时，从父级到子级同步启用

    <template>
        <Suspense>
            <template #default>
                //异步组件
            </template>
            <template #fallback>
                //统一的加载状态
            </template>
        </Suspense>
    </template>

### 12.Proxy\&Reflect

> proxy代理:监听整个对象，而defineProperty是重写整个对象的读取和赋值器，从而达到监听效果，缺点就是新增和删除无法监听，proxy没有整个问题。

```javascript
const proxy = new Proxy(obj,{
	get(target,key){
		console.log('读取:'+key);
		return target[key];
	},
	set(target,key,val){
		if(target[key] !== val){
			console.log('赋值：'+key);
			target[key] = val;
		}
	},
	deleteProperty(target,key){
		console.log("删除："+key);
		return true;
	},
	defineProperty(target,property,descriptor){
		console.log("新增："+key);
		return true;
	}
})
```

> Reflect调用对象基本方法

```javascript
const obj = {
	a:1,
	b:2,
	get c(){
		return this.a + this.b;
	}
}
const proxy = new Proxy(obj,{
	get(target,key){
		console.log('read',key);
		return Reflect.get(target,key,proxy) //get(对象，属性，指向=this)
	}
})

proxy.c
```

### 13.Provide/inject

> 祖组件提供

```javascript
    <script setup>
    import { provide } from "vue"
    let num = ref(100); 
    provide('changeNum',num);
    </script>
```

> 孙组件注入

```javascript
    <script setup>
    import {inject} from "vue"
    const num = inject('changeNum')
    //num修改后全局改变
    </script>
```

### 14.component

> 组件全局注册

```typescript
  app
  .component('ComponentA', ComponentA)
  .component(ComponentB.name, ComponentB)
  .component('ComponentC', ComponentC)
```

### 15.Pinia

> 相比于vuex

    1.支持选项式api和组合式api
    2.没有mutation
    3.没有modules
    4.TS支持更好
    5.自动化代码拆分
    6.体积更小，性能更好

> 引入

    import { createPina } from 'pinia';
    app.use(createPinia());

> 创建

    import { defineStore } from 'pinia';
    export const user = defineStore('user',{
        state:()=>{
            return {
                name:"Mike"
            }
        },
        getters:{
            UpperCaseName(){
                return this.name.toUpperCase()
            }
        },
        actions:{
            changeName(name){
                this.name = name;
            }
        }
    })

> 使用

    <script setup>
    import { storeToRefs } from "pinia"//结构同toRefs
    import { user } from '@/store/user';//按模块引入
    import { common } from '@/store/common';
    const userStore = user();
    const commonStore = common();
    let { name } = userStore;
    const changeNum = ()=>{
        name.value = "Lily" //相比vuex可直接修改state中的值
        userStore.$patch(state=>{ //批量修改方式
            state.name = "Lily";
        })
    }
    </script>

> 持久化插件 pinia-plugin-persist

```javascript
//@/store/index
import {createPinia} from "pinia";
import piniaPluginPersist from "pinia-plugin-persist";
const store = createPinia();
store.use(piniaPluginPersist);
export default store;



//@/main.js
import store from '@/store';
app.use(store);



//@/store/user
import { defineStore } from 'pinia';
export const user = defineStore('user',{
    state:()=>{
        return {
            name:"Mike"
        }
    },
    persist:{
        enabled:true,
        strategies:[{
            key:'xxxx',//默认storeId，例如当前 user
            storage:localStorage,//默认sessionstorage
            path:['name'] //默认state中全部的key
        }]
    }
})
```

### 16.withDefaults

> 编译器宏(^3.4)

```typescript
interface Props {
  msg?: string
  labels?: string[]
}
const props = withDefaults(defineProps<Props>(), {
  msg: 'hello',
  labels: () => ['one', 'two']
})
```

### 17.\$attrs

> vue2中\$listeners移除合并到\$attrs中

```html
//单根节点默认绑定根节点，多根节点使用v-bind指定绑定元素
<template>
  <div>
    {{ msg }}
  </div>
  <div v-bind="$attrs">
    {{ msg }}
  </div>
  <div :style="$attrs.style">
    {{ msg }}
  </div>
</template>

<script setup lang="ts">
//需要引入 vue 中的 useAttrs ，在调用 useAttrs 后会返回当前未被 props 接收的属性。
import { useAttrs } from 'vue'
const attrs = useAttrs()
```

### 18. 全局注册（app.config.globalProperties）

> 直接挂载

```typescript
main.ts

app.config.globalProperties.$baseURL = "/api";
app.config.globalProperties.$addNum = (value: number) => {
    return value++;
};
```

> 插件装卸

```typescript
//baseURLPlugin.ts
import { type App } from "vue"
export const globalPlugin = {
  install(app: App) {
    // 注册想在全局使用的方法和变量
    app.config.globalProperties.$baseURL = "/api";
	app.config.globalProperties.$addNum = (value: number) => {
    	return value++;
	};
  }
}
//main.ts

// 引入插件并安装
import { globalPlugin } from '@/plugins/globalPlugin'
const app = createApp(App).use(globalPlugin )
```

> TS全局声明

```typescript
//globalProperties.d.ts
import { ComponentCustomProperties } from "@vue/runtime-core";
declare module '@vue/runtime-core' {
  // 根据新增加的属性 追加类型声明
  interface ComponentCustomProperties {
	$baseURL: string;
    $addNum (value: number): number;
  }
}
```

> 调用

```html
<template>
	<div>{{$baseURL}}</div>
	<div>{{$addNum(1)}}</div>
</template>
```

```typescript
<script setup lang="ts">
    // getCurrentInstance获取当前组件实例的上下文信息
    import { getCurrentInstance } from "vue"
    // 表示当前组件实例的类型
    import type { ComponentInternalInstance } from "vue"
    // 获取proxy属性 可以访问挂载在全局的实例和方法(需要断言 否则ts报错)
    const { proxy } = getCurrentInstance() as ComponentInternalInstance;
    // 使用全局方法和变量(因proxy可能为null 若不使用?. ts会报错)
    console.log(proxy?.$addNum(2))
    console.log(proxy?.$baseURL)
<script>
```

### 19. 自定义响应式对象 (customRef)

> track:通知vue追踪数据的变化；trigger:通知Vue去重新解析模板;

```typescript
import { customRef } from "vue";
//防抖响应式对象
export function useDebounced<T>(value: T, delay=300,callback:any) {
    let timer:any=null;
    return customRef((track, trigger) => {
        return {
            get() {
                track();//依赖收集
                return value;
            },
            set(newValue:T) {
                clearTimeout(timer);
                timer=setTimeout(()=>{
                    value = newValue;
                    callback(newValue);
                    trigger();//派发更新
                },delay);
            },
        };
    });
}


```

### 20.PropType

> 给一个 prop 标注更复杂的类型定义

```typescript
import type { PropType } from 'vue'
interface Book {
  title: string
  author: string
  year: number
}
export default {
  props: {
    book: {
      // 提供一个比 `Object` 更具体的类型
      type: Object as PropType<Book>,
      required: true
    }
  }
}
```

### 21.ExtractPropTypes

> 导出props类型

```typescript
import type { PropType, ExtractPropTypes } from "vue";

export const props = {
  prop1: {
    type: String,
    required: true
  },
  prop2: {
    type: Array as PropType<string[]>,
    default: ["a", "b", "c"]
  },
  prop3: {
    type: Array as PropType<Record<string, unknown>[]>,
    defalue: []
  }
};

// 导出 Props 类型
export type Props = ExtractPropTypes<typeof props>;
```

### 22.defineOptions

> 定义选项属性(^3.3)

```typescript
defineOptions({
  	name: 'ComponentName',
  	inheritAttrs: false,
	components:{
	}
})
```

    
    

