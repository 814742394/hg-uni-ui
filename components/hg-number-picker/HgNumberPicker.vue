<template>
  <view>
    <!-- 遮罩层 -->
    <view
        class="mask"
        :class="show ? 'show' : ''"
        @tap="closePicker"
    ></view>

    <view class="uni-stat__select">
      <view class="uni-stat-box">
        <view class="uni-select">
          <view class="uni-select__input-box" @click="handleClick">
            <view class="uni-select__input-text">{{innerValue}}</view>
            <uni-icons type="right" color="#c0c4cc" size="21" />
          </view>
        </view>
      </view>
    </view>

    <!-- 数字选择弹窗 -->
    <view
        class="number-picker"
        :class="show ? 'show' : ''"
    >
      <view class="picker-header">
        <button class="picker-btn picker-cancel" @tap="closePicker">取消</button>
<!--        <view class="picker-title">选择数字</view>-->
        <button class="picker-btn picker-confirm" @tap="confirmSelection">完成</button>
      </view>

      <view class="number-grid">
        <view
            v-for="num in range"
            :key="num"
            class="number-item"
            :class="selectedNumber === num ? 'active' : ''"
            @tap="selectNumber(num)"
        >
          {{ num }}
        </view>
      </view>
    </view>
  </view>
</template>

<script>
/**
 * 该组件用于选择数字，数字平铺展开方便选择
 * value：当前值
 * range：数字范围
 */
export default {
  name: "HgNumberPicker",
  props: {
    value: {
      type: [String, Number],
      default: ''
    },
    range: {
      type: Number,
      default: 0
    }
  },
  data() {
    return {
      show: false,
      innerValue: '',
      selectedNumber: null
    };
  },
  watch: {
    value(newVal, oldVal) {
      if (newVal) {
        this.innerValue = newVal
      } else {
        this.innerValue = ''
      }
    }
  },
  methods: {
    handleClick() {
      this.show = true
    },
    selectNumber(num) {
      this.selectedNumber = num;
      this.confirmSelection()
    },
    closePicker() {
      this.selectedNumber = null;
      this.show = false
      this.$emit('close');
    },
    confirmSelection() {
      if (this.selectedNumber) {
        this.innerValue = this.selectedNumber;
        this.show = false
        this.$emit('confirm', this.selectedNumber);
        this.$emit('input', this.selectedNumber);
        this.selectedNumber = null;
      } else {
        uni.showToast({
          title: '请选择一个数字',
          icon: 'none'
        });
      }
    }
  }
};
</script>

<style lang="scss" scoped>
$uni-main-color: #333 !default;
$uni-border-3: #e5e5e5;

/* 遮罩层 */
.mask {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  z-index: 998;
  opacity: 0;
  visibility: hidden;
  transition: all 0.3s;
}

.mask.show {
  opacity: 1;
  visibility: visible;
}

/* 数字选择弹窗 */
.number-picker {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  background: white;
  border-radius: 12px 12px 0 0;
  z-index: 999;
  transform: translateY(100%);
  transition: transform 0.3s ease;
}

.number-picker.show {
  transform: translateY(0);
}

.picker-header {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  padding: 20rpx;
  border-bottom: 1px solid #eee;
}

.picker-btn {
  font-size: 28rpx;
  background: none;
  border: none;
  padding: 2rpx 40rpx;
}

.picker-cancel {
  color: #666;
}

.picker-confirm {
  color: #007AFF;
  font-weight: 500;
}

.picker-title {
  font-size: 36rpx;
  font-weight: 500;
}

.number-grid {
  display: flex;
  flex-wrap: wrap;
  padding: 40rpx;
  justify-content: flex-start;
}

.number-item {
  width: 18%;
  aspect-ratio: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5f5f5;
  border-radius: 16rpx;
  font-size: 36rpx;
  font-weight: 500;
  margin-bottom: 20rpx;
  transition: all 0.2s;
  margin-left: 8rpx;
}

.number-item.active {
  background: #007AFF;
  color: white;
}

.uni-stat__select {
  display: flex;
  align-items: center;
  // padding: 15px;
  /* #ifdef H5 */
  cursor: pointer;
  /* #endif */
  width: 100%;
  flex: 1;
  box-sizing: border-box;
}

.uni-stat-box {
  width: 100%;
  flex: 1;
}

.uni-select {
  font-size: 14px;
  border: 1px solid $uni-border-3;
  box-sizing: border-box;
  border-radius: 4px;
  padding: 0 5px;
  padding-left: 10px;
  position: relative;
  /* #ifndef APP-NVUE */
  display: flex;
  user-select: none;
  /* #endif */
  flex-direction: row;
  align-items: center;
  border-bottom: solid 1px $uni-border-3;
  width: 100%;
  flex: 1;
  height: 35px;

  &--disabled {
    background-color: #f5f7fa;
    cursor: not-allowed;
  }
}

.uni-select__input-box {
  height: 35px;
  position: relative;
  /* #ifndef APP-NVUE */
  display: flex;
  /* #endif */
  flex: 1;
  flex-direction: row;
  align-items: center;
}

.uni-select__input-text {
  // width: 280px;
  width: 100%;
  color: $uni-main-color;
  white-space: nowrap;
  text-overflow: ellipsis;
  -o-text-overflow: ellipsis;
  overflow: hidden;
}
</style>