---
id: framework
language: zh
---

在今年这个稳定的一年里，{react} 再次稳居第一。它有了一个新的归属 —— 独立的 [React 基金会](https://react.dev/blog/2026/02/24/the-react-foundation)，还发布了一个主要版本 —— [React 19.3](https://react.dev/blog/2026/09/09/react-19-3)，让两个视图之间的动画更容易实现。大部分动静都是围绕 React 周边，而不是 React 内部。详见下面的 React 生态。

#### 时隔五年，Solid 2.0

今年的一个重磅发布来自 {solid}，它从第十名跃升至了第五名。在 1.0 发布五年后的十一月，迎来了 [2.0 版本](https://www.solidjs.com/blog/solid-2-0-the-long-hold/)。

Solid 普及了“信号”（Signal）这个概念，当页面中的某个值发生变化时，只有用到这个值的页面元素需要更新。2.0 版本将这个理念扩展到了异步数据处理上。现在，计算属性可以直接返回 Promise，而所有依赖于该值的组件或逻辑都能自动处理等待过程。开发者可以在处理加载状态和竞态条件时写更少的代码了。

这对你的智能体也有帮助：在开发过程中，Solid 能够检测出常见的响应式错误，并告诉你这些错误在哪，以及如何修复。

那么，代价是什么呢。Solid 引入了大量的破坏性变更。这份 [并排对比报告](https://component-party.dev/compare/solid1-vs-solid2/) 可以很好地看出两者有哪些不同。

#### Svelte 和 Vue.js

{svelte} 是第二名，刚刚庆祝了它的十周岁生日 🎂。主要的发布内容是 [SvelteKit 3](https://svelte.dev/blog/sveltekit-3-is-here)，他们团队对其的描述是“同样的框架，经历了进一步的打磨”。

{vuejs} 位列第三，并且正在准备 3.6 版本。它的 Vapor 模式 —— 一种可选的编译组件的模式，不依赖虚拟 DOM —— 在七月已经 [功能完备](https://github.com/vuejs/core/releases/tag/v3.6.0-rc.1)，但还没发布稳定版本。这值得在 2027 年重点关注！