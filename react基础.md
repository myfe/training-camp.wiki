### 简介
React 起源于 Facebook 的内部项目。作为目前前端开发的主流工具，在项目中有着广泛的应用。
[React 中文文档](https://zh-hans.reactjs.org/docs/getting-started.html)
[Git仓库](https://github.com/facebook/react/)

基本使用
```
// index.html
<div id="app"></div>

// index.js
import React from 'react';
import ReactDOM from 'react-dom';

const element = <div>'Hello React'</div>;
ReactDOM.render(element, document.getElementById('app'));

```
### 核心概念

|  概念   | 学习要求  | 相关链接 |
|  ---- | ----  | ---- |
| 组件 & Props  |  理解Props的概念，熟悉class组件和函数式组件的用法 | [组件 & Props](https://zh-hans.reactjs.org/docs/components-and-props.html#function-and-class-components) |
| State & 生命周期 | 理解State的概念，熟悉常用生命周期，例如render，constructor，componentDidMount，componentDidUpdate等 | [生命周期 - 文档](https://zh-hans.reactjs.org/docs/react-component.html) 、[生命周期 - 图谱](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)|
| 状态提升 | 结合Props和State，理解自上而下的数据流，如何更好的处理在多个组件中传递数据的逻辑 | [状态提升](https://zh-hans.reactjs.org/docs/lifting-state-up.html)|
| 事件处理 | 理解JSX中事件的语法。理解class组件中事件回调函数中this的用法 | [事件处理](https://zh-hans.reactjs.org/docs/handling-events.html) |
| 列表 & Key | 理解JSX如何渲染列表和Key的意义 | [列表 & Key](https://zh-hans.reactjs.org/docs/lists-and-keys.html) |
| 组合 vs 继承 | 理解如何通过组合和继承实现组件复用 | [组合 vs 继承](https://zh-hans.reactjs.org/docs/composition-vs-inheritance.html)|

### 进阶
|  概念   | 学习要求  | 相关链接 |
|  ---- | ----  | ---- |
| Context | 理解Context的定义。哪些场景该使用Context，是否有必要使用Context | [Context](https://zh-hans.reactjs.org/docs/context.html)|
| 错误边界 | 理解错误边界的作用，有哪些场景无法使用错误边界 | [错误边界 – React](https://zh-hans.reactjs.org/docs/error-boundaries.html)|
| Fragments | 了解Fragments的用法 | [Fragments – React](https://zh-hans.reactjs.org/docs/fragments.html)|
| 高阶组件 | 理解高阶组件设计模式，如何使用高阶组件复用组件逻辑 | [高阶组件 – React](https://zh-hans.reactjs.org/docs/higher-order-components.html) |
| 受控组件 & 非受控组件 | 理解二者的区别和使用场景 | [受控组件](https://zh-hans.reactjs.org/docs/forms.html#controlled-components) 、  [非受控组件](https://zh-hans.reactjs.org/docs/uncontrolled-components.html) |
| Hook | 理解Hook的定义，Hook与class组件的差异。了解React提供的Hook和自定义Hook | [React Hook](https://zh-hans.reactjs.org/docs/hooks-intro.html) |
| Virtual DOM | 理解概念，如何减少渲染开销 | [Virtual DOM 及内核 – React](https://zh-hans.reactjs.org/docs/faq-internals.html) |
| diff算法 | 虚拟DOM的加速器，提升React性能 | [协调 – React](https://zh-hans.reactjs.org/docs/reconciliation.html) |

### 可以了解
|  概念   | 学习要求  | 相关链接 |
|  ---- | ----  | ---- |
| Context | 理解Context的定义。哪些场景该使用Context，是否有必要使用Context | [Context](https://zh-hans.reactjs.org/docs/context.html)|
| Refs | 获取DOM元素或React节点，了解适用场景| [Refs & DOM](https://zh-hans.reactjs.org/docs/refs-and-the-dom.html#callback-refs) 、[Refs 转发](https://zh-hans.reactjs.org/docs/forwarding-refs.html) |


