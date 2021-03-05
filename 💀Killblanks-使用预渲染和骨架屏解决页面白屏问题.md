<p align="center">
  <img src="https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/179857da171847dba79b304ba947a3d5~tplv-k3u1fbpfcp-watermark.image" />
</p>

## 前言

> 白屏一直是CSR项目诞生来困扰前端的一大问题，如何在低成本的情况下，增加用户的等待时间，减少跳出率，以及提高页面性能，是前端一直在解决的难题，killblanks 作为其中一种的解决方案，将页面节点直接生成骨架屏，通过预渲染让用户能在等待内容加载时显示内容的轮廓，提供了更好的用户体验，并使内容感觉更快。

## 白屏是怎么产生的

<p align="center">
  <img src="https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3c240d27d7484c39b454a23d780444cd~tplv-k3u1fbpfcp-watermark.image" />
</p>

这是一个普通CSR项目的`Chrome performance`截图，可以从快照中看到，白屏的时间大约在330ms左右，

在这段时间里页面的执行逻辑 :

- 请求HTML -> 等待HTML文档 ->  解析HTML -> `请求JS和CSS资源` -> `执行vendors和index.js逻辑`

330ms后页面出现大体框架，页面的执行逻辑：

- `vue render各个组件` -> `mounted页面挂载` -> 调用业务的API请求数据 -> 渲染返回的数据 -> 完整的页面

正是因为CSR项目在`等待文件加载`、`CSSOM 构建`、`JS 解析`等过程中耗费了大量时间，导致了用户会长时间处于不可交互的首屏灰白屏状态，即白屏(blanks)


#### 详细可以看看`寒阳`的文章[构建时预渲染：网页首帧优化实践](https://tech.meituan.com/2018/11/15/first-contentful-paint-practice.html)

## 白屏会影响什么

- [Why Web Performance Matters: Is Your Site Driving Customers Away?](chrome-extension://ikhdkkncnoglghljlkmcimlnlhkeamad/pdf-viewer/web/viewer.html?file=http%3A%2F%2Fwww.mcrinc.com%2Fdocuments%2Fnewsletters%2F201110_why_web_performance_matters.pdf)

<p align="center">
  <img src="https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0670330f69334afab8584245b0e2f869~tplv-k3u1fbpfcp-watermark.image" />
</p>

> 通过分析150多个网站和1.5亿次页面访问的页面放弃数据，戈麦斯发现了游客忠诚度的匮乏，页面响应时间从2秒增加到10秒，页面跳出率增加了38%

 简单来说每增加1s页面的等待时间，对于app来说是跳出率和成交率的下降，对于老板来说就是`赔钱`，对于你来说就是涨不了`工资`

## 目前常用的白屏解决方案

 方案  | [预渲染](https://github.com/chrisvfritz/prerender-spa-plugin) | [SSR](https://ssr.vuejs.org/zh/) | [NSR](https://www.infoq.cn/article/9ukos4xh_6wl4fh1fogl)
------------ | ------------- | ------------- | ------------- |
优点 | 不依赖数据 | SEO 友好，构建方便，FMP比预渲染快 | SEO 友好，首屏性能高, FMP最快 |
缺点 | SEO 不友好，FMP 慢 | 成本高，前端负载压力大 | 成本高，客户端压力大 |

SSR和NSR都是非常好的解决白屏的方案，但是缺点也很明显，成本太高，SSR非常依赖服务的稳定性，对于中小公司而言很少有资源能为前端提供一套稳定的服务器环境，一旦node出现故障，损失很大，而CSR方案则是对于客户端来说成本很高，有很多不确定性。

## 预渲染不是银弹

基于此，`预渲染`可能是最简单也最实际的一种方案，但`预渲染`也并非是银弹，来看看我们团队第一个版本实现的`预渲染`

<p align="center">
  <img src="https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/45ca64e6c02c43aaa57cf1ba35b24cb5~tplv-k3u1fbpfcp-watermark.image" />
</p>


当你高高兴兴的把辛苦做好的预渲染交给视觉视检时，可能换来的是只是一个字`丑`:(

没错，`丑`或者说是`不友好`,`感觉网速很慢`，这些都是看过第一个版本的同事的反应，为什么会这样？

通过两个截图对比可以发现

- 1. 图片未加载导致页面存在大面积的色块

- 2. 后端的请求未返回也造成了页面的空缺甚至是框架的变形

我们发现问题主要在元素占位上，如果能提前对元素进行占位，预渲染就能渲染出很漂亮的页面，那么有没有`方便` `快捷` `好看`的占位元素呢？

当我搜索解决方案的时候发现，早有人提出了一种占位方案

[一种自动化生成骨架屏的方案](https://github.com/Jocs/jocs.github.io/issues/22)

## 骨架屏

是的，正是[@Jocs](https://github.com/Jocs),在18年分享了[一种自动化生成骨架屏的方案](https://github.com/Jocs/jocs.github.io/issues/22),以及后续开源的[page-skeleton-webpack-plugin](https://github.com/ElemeFE/page-skeleton-webpack-plugin),提供了一种成本较低的解决骨架屏的方案，为骨架屏实现方式提供一种新的思路，具体方案可以看看他的文章

比较可惜的是`page-skeleton-webpack-plugin`三年没更新维护了，虽然是一种很可行的方案，但是还有很多能提高的空间，因此我决定在`page-skeleton-webpack-plugin`的基础上，提供一种更方便的方案，这就是[Killblanks](https://warpcgd.github.io/killblanks/)的由来

## [Killblanks](https://warpcgd.github.io/killblanks/)

2020年这个项目正式开始，经过半年的调试和开发，终于成功通过`abtest`测试，落地上线，
并于2021年2月[开源](https://github.com/warpcgd/killblanks),感谢每一位对此付出的人。

<p align="center">
  <img src="https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/179857da171847dba79b304ba947a3d5~tplv-k3u1fbpfcp-watermark.image" />
</p>

## 原理

利用`Purpeteer`能模拟浏览器请求页面的功能，加载谷歌插件[@killblanks/skeleton-ext](https://warpcgd.github.io/killblanks/guides/skeleton-ext/#_1-%E5%AE%89%E8%A3%85)生成骨架屏组件的页面，直出 `html` 文件

## 框架

<p align="center">
  <img src="https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/78cfa14adfde4dbd9439a5ea1949b695~tplv-k3u1fbpfcp-watermark.image" />
</p>

目前[Killblanks](https://warpcgd.github.io/killblanks/)依靠[lerna](https://github.com/lerna/lerna)构建，由三个核心功能组成

- [@killblanks/prerender](https://warpcgd.github.io/killblanks/guides/prerender/) 提供预渲染能力，通过`Purpeteer`读取网页内容，直出HTML
- [@killblanks/skeleton](https://github.com/warpcgd/killblanks/tree/main/packages/skeleton) 魔改了[page-skeleton-webpack-plugin](https://github.com/ElemeFE/page-skeleton-webpack-plugin)的skeleton代码，修复其中一些bug
- [@killblanks/skeleton-ext](https://warpcgd.github.io/killblanks/guides/skeleton-ext/) skeleton的谷歌插件，方便调试和输出骨架屏组件

## 使用

Killblanks使用非常方便，如果你明白其中原理，三分钟即可上手

#### 1. 安装

```sh
  yarn add @killblanks/prerender -D
```

#### 2. 配置

```ts
// webpack.config.js
const prerender = require('@killblanks/prerender')

export default {
  ...
  plugins: [new prerender()]
  ...
}
```
- 详细步骤请查看[@killblanks/prerender](https://warpcgd.github.io/killblanks/guides/prerender/)

#### 3. 使用`@killblanks/skeleton-ext`

- 详细步骤请查看[@killblanks/skeleton-ext](https://warpcgd.github.io/killblanks/guides/skeleton-ext/) 

#### 4. 将生成的骨架屏组件使用在项目中

- 比如像[DEMO](https://github.com/warpcgd/killblanks/blob/main/packages/docs%26demo/docs/.vuepress/components/effect/basic/index.vue)中所做的一样

```js
// index.vue
<template>
  <div class="container">
    <skeleton :show="!!filterProductList.length">
      <div class="productionList">
        <div v-for="(item, key) in filterProductList" :key="item.goods_id + key" class="production">
          xxx
        </div>
      </div>
    </skeleton>
  </div>
</template>

<script>
import skeleton from './skeleton'
export default {
  components: {
    skeleton
  },
  data: () => {
    return {
      filterProductList: []
    }
  },
  mounted() {
    setTimeout(() => {
      const res = JSON.parse(
        `{"goods_id":"5e7d6d331d41c801b95f594f","name":"skeleton-test","photo":"https://o-static.ihago.net/ikxd/e62403ac0d365c57b4dbc1a0ab7e9cf4/128.png","svga_photo":"","tag":"new","type":1,"type":1805,"real_price":199,"price":299,"discount":8000,"update_time":1594695268}`
      )
      this.filterProductList = Array(10).fill(res)
    }, 3000)
  }
}
</script>
```

```js
// skeleton.vue
  <script>
import Vue from 'vue'
const skeletonLoader = {
  name: 'skeletocnLoader',
  functional: true,
  props: {
    show: {
      type: Boolean,
      default: false
    }
  },
  render(h, context) {
    const { show } = context.props
    if (!show || window.__PRERENDER_INJECTED__) {
      const html = `<div>xxx</div>`
      const component = Vue.compile(html)
      return h(component)
    } else {
      return context.children[0]
    }
  }
}
export default skeletonLoader
</script>
```

#### 5. 在浏览器的`console`输入`PRERENDER_SKELETON`

```sh
 在Chrome console中输入`PRERENDER_SKELETON`启动骨架屏预览
```

## 最后效果

<p align="center">
  <img src="https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/6de3787a8eda44ada326dd04fa473897~tplv-k3u1fbpfcp-watermark.image" width="150" />
</p>

## 性能

最后看看`abtest`测试，[Killblanks](https://warpcgd.github.io/killblanks/)带来的页面性能数据上的改变

#### 数据来源:

利用公司在印度尼西亚上线的活动，进行 abtest 得出相关数据

#### 数据:

| type        | total | fcp | lcp |
| ----------- | :---: | --: | --: |
| @killblanks | 1532  | 536ms | 661ms |
| Normal      | 1730  | 990ms | 993ms |

#### [First-contentful-paint(fcp)](https://github.com/w3c/paint-timing)

<p align="center">
  <img src="https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b955d8f38d4a42f2bee0f7f20744d11d~tplv-k3u1fbpfcp-watermark.image")/>
</p>

- FCP 平均值对比：536 : 990 @killblanks 能提升`454ms`, 平均提高`45%`

#### [Largest-contentful-paint(lcp)]()

<p align="center">
  <img src="https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b955d8f38d4a42f2bee0f7f20744d11d~tplv-k3u1fbpfcp-watermark.image" />
</p>

- LCP 平均值对比：661 : 993 @killblanks 能提升`332ms`, 平均提高`33.4%`

## 未来

killblanks未来还有很多功能需要完善，目前正在做的

- 单元测试
- 优化文档
- 支持 react && angular
- 完善 demo

欢迎各位前端朋友可以在[issue](https://github.com/warpcgd/killblanks)留下自己的意见，拒绝白嫖，有时间就为[killblanks](https://github.com/warpcgd/killblanks)点下⭐吧。