<script>
/**
 * 该组件为列表组件，与移动端的作业组件配置结合使用，只有列表区的配置有效
 * pageConfigCode：作业组件的页面编码
 * localColumns：页面直接提供的列表列配置
 * dataSource：列表数据
 * isDel: 是否支持删除
 */
export default {
  name: "HgList",
  props: {
    pageConfigCode: {
      type: String,
      default: ''
    },
    localColumns: {
      type: Array,
      default: null
    },
    dataSource: {
      type: Array,
      default: () => []
    },
    isDel: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      columns: this.localColumns || [],
      url_: {
        getColumns: '/pda/pageConfig/column/getColumns'
      }
    }
  },
  created() {
    if (this.localColumns) return
    this.$tip.loading()
    this.$http.get(this.url_.getColumns, {
      params: {
        code: this.pageConfigCode
      }
    }).then(res => {
      if (res.data.success) {
        this.columns = res.data.result
      } else {
        this.$tip.error(res.data.message)
      }
    }).catch(res => {
      this.$tip.error(res.data.message)
    }).finally(() => {
      this.$tip.loaded()
    })
  },
  methods: {
    deleteItem(item) {
      this.$emit('deleteItem', item)
    },
    selectItem(item) {
      this.$emit('selectItem', item)
    }
  },
  computed: {
    titleLabel: function () {
      let dt = this.columns.find(item => item.showType === 'TITLE')
      return dt ? dt.fieldLable : ''
    },
    title: function () {
      let dt = this.columns.find(item => item.showType === 'TITLE')
      return dt ? dt.fieldName : ''
    },
    flagLabel: function () {
      let dt = this.columns.find(item => item.showType === 'FLAG')
      return dt ? dt.fieldLable : ''
    },
    flag: function () {
      let dt = this.columns.find(item => item.showType === 'FLAG')
      return dt ? dt.fieldName : ''
    },
    subTitleLabel: function () {
      let dt = this.columns.find(item => item.showType === 'SUB_TITLE')
      return dt ? dt.fieldLable : ''
    },
    subTitle: function () {
      let dt = this.columns.find(item => item.showType === 'SUB_TITLE')
      return dt ? dt.fieldName : ''
    },
    contentColumns: function () {
      return this.columns.filter(item => item.showType === 'CONTENT')
    }
  }
}
</script>

<template>
  <uni-list>
    <uni-list-item
        v-for="(item, index) in dataSource"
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
            <view class="list-item-body-center-header">
              <text class="list-item-body-title">{{ titleLabel ? titleLabel + item[title] : item[title] }}</text>
              <text class="list-item-body-sub-title">{{ subTitleLabel ? subTitleLabel + item[subTitle] : item[subTitle] }}</text>
              <text v-show="item[flag]" class="badge">{{ flagLabel ? flagLabel + item[flag] : item[flag] }}</text>
            </view>
            <view>
              <text class="list-item-body-text" :key="columnIndex" v-for="(columnItem, columnIndex) in contentColumns">
                {{ item[columnItem.fieldName] ?
                  (columnItem.fieldLable ? columnItem.fieldLable + item[columnItem.fieldName] : item[columnItem.fieldName]) : ''
                }}
              </text>
            </view>
          </view>
        </view>
      </template>
      <template v-slot:footer>
        <uni-icons v-show="isDel" type="trash" size="22" color="#ff3b30" @click="deleteItem(item)"></uni-icons>
      </template>
    </uni-list-item>
  </uni-list>
</template>

<style lang="scss" scoped>
$fontSize12: 12px !default;
$fontSize18: 18px !default;
$primaryRgba50: rgba(1, 97, 233, 0.5) !default;
$gray: #666666 !default;
$fadeGray: #eaeaea !default;
$formTopBtmSpacing: 16upx !default;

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
  width: 100%;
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

.list-item-body-center-header {
  display: flex;
  flex-direction: row;
  justify-content: space-between; /* 新增：使子元素两端对齐 */
  flex-shrink: 0;
}

.list-item-body-title {
  color: black;
  font-size: 15px;
}

.list-item-body-sub-title {
  color: black;
  font-size: 13px;
}

.list-item-body-text {
  flex: 1;
  color: #9f9f9f;
  font-size: 13px;
  margin-right: 5px;
}

.badge{
  font-size: $fontSize12;
  color: $gray;
  background-color: $fadeGray;
  height: 18px;
  line-height: 18px;
  border-radius: 10px;
  padding: 0 6px;
  font-weight: 500;
  //display: inline-block;
  white-space: nowrap;
  flex-shrink: 0;
}

::v-deep .uni-list-item__container {
  align-items: center !important;
  padding: 8px 5px !important;
}
::v-deep .uni-list-item__content {
  padding-left: 10px !important;
}
</style>
