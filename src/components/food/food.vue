<template>
  <transition name="slide">
    <div v-show="showFlag" class="food" ref="food">
      <div class="food-content">
        <!-- 图片头部 -->
        <div class="image-header">
          <img :src="food.image" :alt="food.name">
          <div class="back" @click="hide">
            <i class="icon-arrow_lift"></i>
          </div>
        </div>

        <!-- 基本信息 -->
        <div class="content">
          <h1 class="title">{{ food.name }}</h1>
          <div class="detail">
            <span class="sell-count">月售{{ food.sellCount }}份</span>
            <span class="rating">好评率{{ food.rating }}%</span>
          </div>
          <div class="price">
            <span class="now">￥{{ food.price }}</span>
            <span v-if="food.oldPrice" class="old">￥{{ food.oldPrice }}</span>
          </div>
          <div class="cartcontrol-wrapper">
            <cartcontrol :food="food" @add="onFoodAdd"></cartcontrol>
          </div>
          <button 
            v-if="!food.count || food.count === 0"
            class="buy"
            @click="addFirst"
          >
            加入购物车
          </button>
        </div>

        <!-- 商品信息 -->
        <split v-if="food.info"></split>
        <div v-if="food.info" class="info">
          <h1 class="title">商品信息</h1>
          <p class="text">{{ food.info }}</p>
        </div>

        <!-- 商品评价 -->
        <split></split>
        <div class="rating">
          <h1 class="title">商品评价</h1>
          <ratingselect 
            :select-type.sync="selectType"
            :only-content.sync="onlyContent"
            :desc="desc"
            :ratings="food.ratings"
          ></ratingselect>

          <div class="rating-wrapper">
            <ul v-if="food.ratings && food.ratings.length">
              <li 
                v-for="rating in displayRatings"
                :key="`${rating.username}-${rating.rateTime}`"
                class="rating-item border-1px"
              >
                <div class="user">
                  <span class="name">{{ rating.username }}</span>
                  <img 
                    class="avatar" 
                    width="12" 
                    height="12" 
                    :src="rating.avatar"
                    :alt="rating.username"
                  >
                </div>
                <div class="time">{{ rating.rateTime | formatDate }}</div>
                <p class="text">
                  <i :class="ratingIconClass(rating.rateType)"></i>
                  {{ rating.text }}
                </p>
              </li>
            </ul>
            <div v-else class="no-rating">暂无评价</div>
          </div>
        </div>
      </div>
    </div>
  </transition>
</template>

<script>
import BScroll from 'better-scroll';
import Vue from 'vue';
import { formatDate } from 'common/js/date';
import cartcontrol from 'components/cartcontrol/cartcontrol';
import ratingselect from 'components/ratingselect/ratingselect';
import split from 'components/split/split';

const RATING_ALL = 2;
const RATING_POSITIVE = 0;
const RATING_NEGATIVE = 1;

export default {
  name: 'Food',
  components: {
    cartcontrol,
    ratingselect,
    split
  },
  props: {
    food: {
      type: Object,
      default: () => ({})
    }
  },
  data() {
    return {
      showFlag: false,
      selectType: RATING_ALL,
      onlyContent: true,
      scroll: null,
      desc: {
        all: '全部',
        positive: '推荐',
        negative: '吐槽'
      }
    };
  },
  computed: {
    displayRatings() {
      if (!this.food.ratings) {
        return [];
      }

      return this.food.ratings.filter(rating => {
        if (this.onlyContent && !rating.text) {
          return false;
        }
        if (this.selectType === RATING_ALL) {
          return true;
        }
        return rating.rateType === this.selectType;
      });
    }
  },
  watch: {
    selectType() {
      this.$nextTick(() => {
        this.scroll && this.scroll.refresh();
      });
    },
    onlyContent() {
      this.$nextTick(() => {
        this.scroll && this.scroll.refresh();
      });
    }
  },
  filters: {
    formatDate(time) {
      const date = new Date(time);
      return formatDate(date, 'yyyy-MM-dd hh:mm');
    }
  },
  methods: {
    show() {
      this.showFlag = true;
      this.selectType = RATING_ALL;
      this.onlyContent = true;
      
      this.$nextTick(() => {
        if (!this.scroll) {
          this.scroll = new BScroll(this.$refs.food, {
            click: true
          });
        } else {
          this.scroll.refresh();
        }
      });
    },
    hide() {
      this.showFlag = false;
    },
    addFirst() {
      this.$emit('add', event.target);
      Vue.set(this.food, 'count', 1);
    },
    onFoodAdd(target) {
      this.$emit('add', target);
    },
    ratingIconClass(rateType) {
      return rateType === RATING_POSITIVE 
        ? 'icon-thumb_up' 
        : 'icon-thumb_down';
    }
  },
  beforeDestroy() {
    if (this.scroll) {
      this.scroll.destroy();
      this.scroll = null;
    }
  }
};
</script>

<style lang="stylus" scoped>
@import "../../common/stylus/mixin.styl"

$border-color = rgba(7, 17, 27, 0.1)

.food
  position: fixed
  left: 0
  top: 0
  bottom: 48px
  z-index: 30
  width: 100%
  background: #fff

  &.slide-enter-active, &.slide-leave-active
    transition: transform 0.2s ease

  &.slide-enter, &.slide-leave-to
    transform: translate3d(100%, 0, 0)

  .image-header
    position: relative
    width: 100%
    padding-top: 100%

    img
      position: absolute
      top: 0
      left: 0
      width: 100%
      height: 100%
      display: block

    .back
      position: absolute
      top: 10px
      left: 0
      z-index: 10
      cursor: pointer

      .icon-arrow_lift
        display: block
        padding: 10px
        font-size: 20px
        color: #fff
        text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3)
        transition: all 0.2s

        &:hover
          transform: scale(1.1)

  .content
    position: relative
    padding: 18px

    .title
      line-height: 14px
      margin-bottom: 8px
      font-size: 14px
      font-weight: 700
      color: rgb(7, 17, 27)

    .detail
      margin-bottom: 18px
      line-height: 10px
      font-size: 0

      .sell-count, .rating
        font-size: 10px
        color: rgb(147, 153, 159)

      .sell-count
        margin-right: 12px

    .price
      font-weight: 700
      line-height: 24px
      margin-bottom: 8px

      .now
        margin-right: 8px
        font-size: 14px
        color: rgb(240, 20, 20)

      .old
        text-decoration: line-through
        font-size: 10px
        color: rgb(147, 153, 159)

    .cartcontrol-wrapper
      position: absolute
      right: 12px
      bottom: 12px

    .buy
      position: absolute
      right: 18px
      bottom: 18px
      z-index: 10
      height: 24px
      line-height: 24px
      padding: 0 12px
      box-sizing: border-box
      border-radius: 12px
      border: none
      font-size: 10px
      font-weight: 600
      color: #fff
      background: rgb(0, 160, 220)
      cursor: pointer
      transition: all 0.2s

      &:hover
        background: rgb(0, 140, 200)
        box-shadow: 0 2px 8px rgba(0, 160, 220, 0.3)

      &:active
        transform: scale(0.95)

  .info
    padding: 18px

    .title
      line-height: 14px
      margin-bottom: 6px
      font-size: 14px
      font-weight: 600
      color: rgb(7, 17, 27)

    .text
      line-height: 24px
      padding: 0 8px
      font-size: 12px
      color: rgb(77, 85, 93)

  .rating
    padding-top: 18px

    .title
      line-height: 14px
      margin-left: 18px
      margin-bottom: 12px
      font-size: 14px
      font-weight: 600
      color: rgb(7, 17, 27)

    .rating-wrapper
      padding: 0 18px

      .rating-item
        position: relative
        padding: 16px 0
        border-1px($border-color)

        &:last-child
          border-none()

        .user
          position: absolute
          right: 0
          top: 16px
          line-height: 12px
          font-size: 0

          .name
            display: inline-block
            margin-right: 6px
            vertical-align: top
            font-size: 10px
            color: rgb(147, 153, 159)

          .avatar
            border-radius: 50%

        .time
          margin-bottom: 6px
          line-height: 12px
          font-size: 10px
          color: rgb(147, 153, 159)

        .text
          line-height: 16px
          font-size: 12px
          color: rgb(7, 17, 27)

          .icon-thumb_up, .icon-thumb_down
            margin-right: 4px
            line-height: 16px
            font-size: 12px

          .icon-thumb_up
            color: rgb(0, 160, 220)

          .icon-thumb_down
            color: rgb(147, 153, 159)

      .no-rating
        padding: 16px 0
        text-align: center
        font-size: 12px
        color: rgb(147, 153, 159)
</style>
