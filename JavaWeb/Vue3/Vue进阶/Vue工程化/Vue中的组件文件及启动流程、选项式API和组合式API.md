![](G:\JavaWeb\asset\Vue中的默认首页、main.js、APP.vue的执行流程.png)

![](G:\JavaWeb\asset\Vue中的选项式和组合式API.png)

![](G:\JavaWeb\asset\组合式API的一些注意点.png)

`<script setup>` 是 Vue 3 的语法糖，作用就是让代码写起来更简洁：不用 export default、不用手动 return、导入组件自动注册，定义完模板直接用，少写很多模板代码。（总而言之，加上`setup`本质是对当前组件进行一些预处理的操作，此时在`script`标签我们就能使用组合式api了）

## 1. 对比：不写 setup vs 写 setup

### 老式写法（普通 `<script>`）

```vue
<script>
import { ref } from 'vue'

export default {
  setup() {
    const message = ref('Hello Vue')
    
    // 重点：定义完必须return出去，template才能用
    return {
      message
    }
  }
}
</script>

<template>
  <h1>{{ message }}</h1>
</template>
```

### 新式写法（`<script setup>`）

```vue
<script setup>
import { ref } from 'vue'

const message = ref('Hello Vue')
// 不用return！直接定义，模板里就能用
</script>

<template>
  <h1>{{ message }}</h1>
</template>
```

------

## 2. 为什么要这么写（核心好处）

### 好处 1：不用手动 return

老式写法里，你定义了变量、函数，必须手动 `return { xxx }` 出去，template 才能用。 写多了特别繁琐，还容易忘。

<script setup> 直接帮你做了这件事：顶层定义的变量、函数，自动暴露给 template，不用 return。



![](G:\JavaWeb\asset\Vue中的单文件组件.png)

# Vue 项目启动流程详解

## 核心：三个文件怎么串起来的

这张图展示的就是一个 Vue 项目从浏览器打开到页面显示 "Hello Vue" 的完整链路，三个文件各司其职：

```apl
index.html  →  main.js  →  App.vue
(首页入口)     (启动入口)    (根组件)
```

------

## 1. index.html（默认首页）

浏览器打开页面，最先加载的就是这个 HTML 文件。 里面有两个关键位置被红框标出来了：

```js
<!-- 挂载点：Vue最终要把组件渲染到这个div里 -->
<div id="app"></div>

<!-- 引入JS入口文件 -->
<script type="module" src="/src/main.js"></script>
```

**作用：**

- `<div id="app">` 是一个**空的占位 div**，相当于一个 "坑位"，等着 Vue 把组件内容填进来
- 第二行告诉浏览器：加载完 HTML 后，去执行 `src/main.js` 这个 JS 文件

------

## 2. main.js（入口文件）

这是 JS 的入口，相当于 Java 的 main 方法。 图里圈出来了两行核心代码：

```js
// 第4行：引入App.vue这个根组件
import App from './App.vue'

// 第6行：创建Vue应用，并把App组件挂载到index.html的#app位置
createApp(App).mount('#app')
```

**执行流程：**

1. `import App from './App.vue'` → 把 App.vue 组件拿进来
2. `createApp(App)` → 创建一个 Vue 应用实例，根组件是 App
3. `.mount('#app')` → 找到 index.html 里那个 `<div id="app">`，把 App 组件的内容渲染进去

> 这里的 `#app` 和 index.html 里的 `id="app"` 是**一一对应**的关系，mount 就是 "挂载、填进去" 的意思。

------

## 3. App.vue（根组件）

这是整个应用最顶层的组件，图里展示了一个最基础的 `.vue` 文件结构：

```vue
<script setup>
// JS逻辑部分：定义数据
import { ref } from 'vue'
const message = ref('Hello Vue')
</script>

<template>
  <!-- HTML结构部分：页面长啥样 -->
  <h1>{{ message }}</h1>
</template>

<style scoped>
  /* CSS样式部分：长什么样的颜色、大小 */
</style>
```

**三部分各管各的：**

- `<script setup>`：写 JS 逻辑，定义了一个变量 `message = 'Hello Vue'`
- `<template>`：写 HTML 结构，`{{ message }}` 是插值语法，会把 message 的值显示到页面上
- `<style scoped>`：写样式，`scoped` 表示这些样式只作用于当前组件

------

## 完整启动链路（一句话串起来）

1. 浏览器打开页面 → 加载 `index.html`
2. index.html 里写了要加载 `/src/main.js` → 浏览器去执行 main.js
3. main.js 引入了 App.vue 组件 → 拿到根组件
4. `mount('#app')` → 把 App.vue 的内容，渲染到 index.html 里那个 `<div id="app">` 空位上
5. 最终页面上显示出 `<h1>Hello Vue</h1>`