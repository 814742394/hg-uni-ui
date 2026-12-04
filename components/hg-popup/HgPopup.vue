<template>
  <view>
    <hg-popup-input :readonly="!isScan" :clearable="!localOptions || !disabled" :disabled="disabled" :placeholder="placeholder" v-model="innerValue" :isScan="isScan" @clear="handleClear" @confirm="handleConfirm">
      <template v-slot:suffix2>
        <uni-icons type="search" size="24" color="#c1c4cb" style="margin-right: 8px" @click="handleClick()"></uni-icons>
      </template>
    </hg-popup-input>
    <!-- 遮罩层 -->
    <view v-if="visible" class="mask" @tap="close">
      <!-- 弹窗内容 -->
      <view class="dialog" @tap.stop>
        <uni-section :title="localOptions ? localOptions.title : cgRpConfigName" type="line" titleFontSize="15px">
          <template v-slot:right>
            <view class="section-right">
              <uni-pagination :show-icon="true" :total="localOptions ? localRecords.length : total" v-model="current" :pageSize="pageSize" title="标题文字" style="margin-right: 8px" />
              <uni-icons type="search" size="25" color="#616d80" style="margin-right: 8px" @click="handleSearch"></uni-icons>
              <uni-icons type="refreshempty" size="25" color="#616d80" @click="handleAllSearchClear"></uni-icons>
            </view>
          </template>
        </uni-section>

        <!-- 搜索区域 -->
        <view class="search-bar">
          <uni-forms :label-width="85" label-align="right" :modelValue="formData">
            <uni-forms-item :key="index" :label="item.label" v-for="(item, index) in searchFields">
              <hg-popup-input clearable v-model="formData[item.field]" @clear="handleSearchClear(item.field)" @confirm="handleSearchConfirm"/>
            </uni-forms-item>
          </uni-forms>
        </view>

        <view class="list-container">
          <view v-if="localOptions && !localRecords.length" class="local-empty">没有符合条件的记录</view>
          <uni-list>
            <uni-list-item
                v-for="(item, index) in visibleRows"
                :key="index"
                :clickable="true"
                @click="selectItem(item)">
              <template v-slot:body>
                <view class="list-item-body">
                  <view class="list-item-body-header">
                    <view class="title-num">
                      <i class="num">{{ index + 1 }}</i>
                    </view>
                  </view>
                  <view class="list-item-body-center">
                    <text class="list-item-body-title">{{ item[title] }}</text>
                    <view>
                      <text class="list-item-body-text" :key="columnIndex" v-for="(columnItem, columnIndex) in displayColumns">
                        {{ columnItem.title + ':' + item[columnItem.dataIndex] }}
                      </text>
                    </view>
                  </view>
                </view>
              </template>
            </uni-list-item>
          </uni-list>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
import HgPopupInput from './HgPopupInput.vue'

/**
 * 该组件和pc端hgpopup使用方式基本一致，读取的pc端的弹窗配置数据，
 * code：弹窗code
 * pageSize：一页展示多少条数据，默认 50
 * filter：要展示的字段，默认展示所有弹窗配置中勾选了是否显示的字段
 * param：弹窗传参
 * isScan：是否支持扫码，默认false
 * localOptions：可选的本地数据配置，包含 title、rows、columns、queryInfos
 */
export default {
  name: 'HgPopup',
  components: { HgPopupInput },
  props: {
    code: String,
    localOptions: {
      type: Object,
      default: null
    },
    customReturnField: String,
    title: {
      type: String,
      default: '选择数据'
    },
    // 是否禁用输入框
    disabled: {
      type: Boolean,
      default: uni.$u.props.input.disabled
    },
    pageSize: {
      type: Number,
      default: 50
    },
    value: {
      type: [String, Number],
      default: ''
    },
    filter: {
      type: Array,
      default: () => []
    },
    param: {
      type: Object,
      default: () => ({})
    },
    placeholder: String,
    isScan: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      innerValue: this.value,
      visible: false,
      formData: {},
      localFilters: {},
      cgRpConfigId: '',
      cgRpConfigName: '',
      columns: [],
      dataSource: [],
      queryInfos: [],
      total: 0,
      current: 1,
      url_: {
        getRpColumns: '/online/cgreport/api/getRpColumns',
        getData: '/online/cgreport/api/getData',
        getQueryInfo: '/online/cgreport/api/getQueryInfo'
      }
    }
  },
  computed: {
    searchFields() {
      return this.localOptions ? this.localOptions.queryInfos : this.queryInfos
    },
    displayColumns() {
      return this.localOptions ? this.localOptions.columns : this.columns
    },
    localRecords() {
      if (!this.localOptions) return []
      return this.localOptions.rows.filter(row => this.searchFields.every(({ field }) => {
        const search = String(this.localFilters[field] || '').trim().toLowerCase()
        const value = row[field] == null ? '' : String(row[field]).toLowerCase()
        return value.includes(search)
      }))
    },
    visibleRows() {
      if (!this.localOptions) return this.dataSource
      const start = (this.current - 1) * this.pageSize
      return this.localRecords.slice(start, start + this.pageSize)
    }
  },
  watch: {
    current(newVal, oldVal) {
      if (!this.localOptions) this.getData()
    },
    value(newVal, oldVal) {
      this.innerValue = newVal
    },
    innerValue(newVal, oldVal) {
      this.$emit('input', newVal)
    }
  },
  created() {

  },
  methods: {
    handleConfirm() {
      this.$emit('confirm')
    },
    handleClick() {
      if (this.disabled) {
        return
      }
      this.visible = true
      if (this.localOptions) {
        this.handleSearch()
        return
      }
      this.getRpColumns()
    },
    getRpColumns() {
      this.$tip.loading()
      this.$http.get(this.url_.getRpColumns + '/' + this.code).then(res => {
        if (res.data.success) {
          if (res.data.result) {
            // if (this.filter.length > 0) {
            //   this.columns.forEach(item => {
            //     item.show = this.filter.some(it => it === item.dataIndex);
            //   })
            // } else {
            //   this.columns.forEach(item => item.show = true)
            // }
            if (this.filter.length > 0) {
              this.columns = res.data.result.columns.filter(item => this.filter.some(it => it === item.dataIndex))
            } else {
              this.columns = res.data.result.columns
            }

            this.cgRpConfigId = res.data.result.cgRpConfigId
            this.cgRpConfigName = res.data.result.cgRpConfigName

            this.getData()
            this.getQueryInfo()
          }
        } else {
          this.$tip.error(res.data.message)
        }
      }).catch(res => {
        this.$tip.error(res.data.message)
      }).finally(() => {
        this.$tip.loaded()
      })
    },
    getData() {
      this.$tip.loading()
      let params = {
        pageNo: this.current,
        pageSize: this.pageSize,
        order: 'desc'
      }
      for (let key in this.formData) {
        if (this.formData[key]) {
          params[key] = this.formData[key]
        }
      }
      for (let key in this.param) {
        if (this.param[key]) {
          params['self_' + key] = this.param[key]
        }
      }
      this.$http.get(this.url_.getData + '/' + this.cgRpConfigId, {params: params}).then(res => {
        if (res.data.success) {
          if (res.data.result) {
            this.dataSource = res.data.result.records
            this.total = res.data.result.total
          }
        } else {
          this.$tip.error(res.data.message)
        }
      }).catch(res => {
        this.$tip.error(res.data.message)
      }).finally(() => {
        this.$tip.loaded()
      })
    },
    getQueryInfo() {
      this.$tip.loading()
      this.$http.get(this.url_.getQueryInfo + '/' + this.cgRpConfigId).then(res => {
        if (res.data.success) {
          if (res.data.result) {
            this.queryInfos = res.data.result
          }
        } else {
          this.$tip.error(res.data.message)
        }
      }).catch(res => {
        this.$tip.error(res.data.message)
      }).finally(() => {
        this.$tip.loaded()
      })
    },
    handleSearchConfirm() {
      this.handleSearch()
    },
    handleSearch() {
      this.current = 1
      if (this.localOptions) {
        this.localFilters = { ...this.formData }
        return
      }
      this.getData()
    },
    handleClear() {
      this.$emit('callback', null);
      this.$emit('input', '')
    },
    handleSearchClear(key) {
      this.formData[key] = ''
      this.handleSearch()
    },
    handleAllSearchClear() {
      for (let key in this.formData) {
        this.formData[key] = ''
      }
      this.handleSearch()
    },
    // 关闭弹窗
    close() {
      this.visible = false
      this.$emit('close');
      for (let key in this.formData) {
        this.formData[key] = ''
      }
    },
    // 选择物料项
    selectItem(item) {
      console.log(item)
      this.innerValue = item[this.customReturnField]
      this.$emit('callback', item);
      this.$emit('input', this.innerValue)
      this.close();
    }
  }
}
</script>

<style lang="scss" scoped>
$fontSize18: 18px !default;
$primaryRgba50: rgba(1, 97, 233, 0.5) !default;
$formTopBtmSpacing: 16upx !default;

/* 遮罩层 */
.mask {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: flex-end;
  z-index: 999;
}

/* 弹窗容器 */
.dialog {
  width: 100vw;
  height: 80vh;
  background-color: #ffffff;
  border-radius: 10px 10px 0 0;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.15);
}

/* 搜索区域 */
.search-bar {
  padding: 8px;
  border-bottom: 1px solid #eee;
}

.local-empty {
  padding: 20px 12px;
  text-align: center;
  color: #575e69;
}

.title-num{
  width: $formTopBtmSpacing*3.5;
  height: $formTopBtmSpacing*3.5;
  border-radius: $formTopBtmSpacing;
  background-color: $primaryRgba50;
  color: #fff;
  text-align: center;
  line-height: $formTopBtmSpacing*3.5;
  font-size: $fontSize18;
}

.list-item-body {
  display: flex;
  flex-direction: row;
}

.list-item-body-header {
  display: flex;
  justify-content: center;
  align-items: center;
}

.list-item-body-center {
  display: flex;
  flex-direction: column;
  margin-left: 5px;
}

.list-item-body-title {
  color: black;
  font-size: 15px;
}

.list-item-body-text {
  flex: 1;
  color: #9f9f9f;
  font-size: 13px;
  margin-right: 5px;
}

/* 列表容器 */
.list-container {
  flex: 1;
  overflow-y: auto;
}

.section-right {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
}
</style>
