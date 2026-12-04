<script>
/**
 * 该组件为下拉选择组件
 * rangeKey：下拉框中展示的字段
 * rangeValue：下拉框绑定值字段
 * dataSource：下拉框数据
 */
export default {
  name: "HgPicker",
  props: {
    value: {
      type: [String, Number],
      default: ''
    },
    dataSource: {
      type: Array,
      default: () => []
    },
    rangeKey: {
      type: String,
      default: 'name'
    },
    rangeValue: {
      type: String,
      default: 'id'
    },
    autoSelect: {
      type: Boolean,
      default: true
    },
    placeholder: {
      type: String,
      default: ''
    },
    // 是否禁用
    disabled: {
      type: Boolean,
      default: uni.$u.props.input.disabled
    },
  },
  data() {
    return {
      index: this.autoSelect ? 0 : this.dataSource.findIndex(item => item[this.rangeValue] === this.value)
    }
  },
  watch: {
    value(newVal, oldVal) {
      if (newVal) {
        this.index = this.dataSource.findIndex(item => item[this.rangeValue] === newVal)
      } else {
        this.index = -1
      }
    },
    dataSource(newVal, oldVal) {
      if (!this.autoSelect) {
        this.index = newVal.findIndex(item => item[this.rangeValue] === this.value)
      } else if (newVal && newVal.length > 0) {
        this.index = 0
        this.$emit('input', this.dataSource[this.index][this.rangeValue])
      } else {
        this.index = -1
      }
    }
  },
  computed: {
    pickerShow() {
      return this.dataSource.length > 0 && this.index >= 0 ? this.dataSource[this.index][this.rangeKey] : this.placeholder
    }
  },
  methods: {
    handleChange(e) {
      this.index = e.detail.value
      this.$emit('input', this.dataSource[this.index][this.rangeValue])
      this.$emit('change', this.dataSource[this.index][this.rangeValue])
    }
  }
}
</script>

<template>
  <picker :disabled="disabled" @change="handleChange" :value="index" :range="dataSource" :range-key="rangeKey" class="hg-picker">
    <view class="uni-input">{{ pickerShow }}</view>
  </picker>
</template>

<style scoped>

</style>