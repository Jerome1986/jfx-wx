<script setup lang="ts">
import SectionHeader from '@/components/SectionHeader.vue'
import type { HomeProductItem } from '@/types/product'

const emit = defineEmits<{
  more: []
}>()

const props = defineProps<{
  products: HomeProductItem[]
}>()

const openDetail = (item: HomeProductItem) =>
  uni.navigateTo({ url: `/pages/productDetail/productDetail?id=${item.id}` })
</script>

<template>
  <view class="product-recommendation">
    <section-header title="单品焕新" sub-title="甄选好物推荐，品质触手可及" @more="emit('more')" />
    <view class="product-list">
      <view
        v-for="item in props.products"
        :key="item.id"
        class="product-card"
        @click="openDetail(item)"
      >
        <view class="product-cover">
          <image v-if="item.cover" class="product-image" :src="item.cover" mode="aspectFill" />
        </view>
        <view class="product-info">
          <view class="product-name">{{ item.name }}</view>
          <view class="product-price"><text>¥</text>{{ item.price }}</view>
        </view>
      </view>
    </view>
  </view>
</template>

<style scoped lang="scss">
.product-recommendation {
  margin-top: 24rpx;
  padding-bottom: 28rpx;
}

.product-list {
  display: flex;
  padding: 24rpx;
  flex-wrap: wrap;
  gap: 16rpx;
}

.product-card {
  width: calc((100% - 16rpx) / 2);
  overflow: hidden;
  background: #fff;
  border-radius: 16rpx;
}

.product-cover {
  display: flex;
  height: 300rpx;
  justify-content: center;
  align-items: center;
  background: #f5efeb;
}

.product-cover.cover-cool {
  background: #edf2f3;
}

.product-cover.cover-light {
  background: #f1f0ed;
}

.product-cover.cover-sand {
  background: #f3eee5;
}

.product-image {
  width: 100%;
  height: 100%;
}

.product-cover-placeholder {
  color: #aaa39d;
  font-size: 23rpx;
}

.product-info {
  padding: 16rpx 18rpx 18rpx;
}

.product-name {
  @include ellipsis(2);
  min-height: 72rpx;
  color: #333;
  font-size: 25rpx;
  font-weight: 500;
  line-height: 36rpx;
}

.product-price {
  margin-top: 12rpx;
  color: #e52d24;
  font-size: 30rpx;
  font-weight: 600;
  line-height: 42rpx;

  text {
    margin-right: 3rpx;
    font-size: 22rpx;
  }
}
</style>
