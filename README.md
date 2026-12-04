# HG 移动端组件库

适用于 uni-app Vue 2。组件以 `.vue` 源码分发，由业务项目编译。宿主项目需要先初始化 uView 2，`hg-picker` 从 `uni.$u.props.input.disabled` 读取禁用状态的默认值。

## 本地试装

在组件库根目录执行 `npm pack --dry-run` 检查文件清单，再执行 `npm pack` 生成当前版本的压缩包。在业务项目中用 `npm install --no-save <压缩包绝对路径>` 试装。

## hg-picker

在页面中显式导入并注册组件。

```vue
<template>
  <hg-picker v-model="selectedId" :data-source="options" @change="onChange" />
</template>

<script>
import HgPicker from 'hg-uni-ui/components/hg-picker/HgPicker.vue'

export default {
  components: { HgPicker },
  data() {
    return {
      selectedId: 1,
      options: [{ id: 1, name: '选项一' }, { id: 2, name: '选项二' }]
    }
  },
  methods: {
    onChange(id) {
      console.log(id)
    }
  }
}
</script>
```

`range-key` 和 `range-value` 分别指定显示字段和绑定值字段，默认是 `name` 和 `id`。`auto-select` 默认开启，数据源更新为非空数组时会选中首项并更新 `v-model`。用户选择时，`change` 返回所选项的绑定值。

## hg-list、hg-popup 和 hg-number-picker

在页面中显式导入并注册需要的组件。宿主项目需要通过 `easycom` 或其他方式注册 `@dcloudio/uni-ui` 的 `uni-*` 组件。

```js
import HgList from 'hg-uni-ui/components/hg-list/HgList.vue'
import HgPopup from 'hg-uni-ui/components/hg-popup/HgPopup.vue'
import HgNumberPicker from 'hg-uni-ui/components/hg-number-picker/HgNumberPicker.vue'
```

- `hg-list` 用 `data-source` 接收数据，通过 `local-columns` 传入列配置，或通过 `page-config-code` 向宿主的 `/pda/pageConfig/column/getColumns` 接口加载列配置。远程模式依赖 `$http.get` 和 `$tip` 的 `loading`、`error`、`loaded` 方法。
- `hg-popup` 支持通过 `local-options` 传入 `title`、`rows`、`columns` 和 `queryInfos`，远程模式通过 `code` 使用 JEECG 在线报表接口，并依赖同样的 `$http` 和 `$tip`。弹窗在内部注册输入框。宿主需要初始化 uView 2，从 `uni.scss` 引入 `uview-ui/theme.scss`，并注册 uView 的 `u-icon`。
- `hg-number-picker` 用 `range` 指定数字范围，通过 `v-model` 绑定值。选中时发出 `confirm`，关闭时发出 `close`。

`hg-list` 和 `hg-popup` 的 Sass 样式提供默认值，宿主可在 `uni.scss` 中继续覆盖同名变量。
