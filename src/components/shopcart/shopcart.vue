<template>
  <div class="shopcart">
    <div class="content" @click="toggleList">
      <div class="content-left">
        <div class="logo-wrapper">
          <div class="logo" :class="{'highlight': totalCount > 0}">
            <i class="icon-shopping_cart" :class="{'highlight': totalCount > 0}"></i>
          </div>
          <div class="num" v-show="totalCount > 0">{{ totalCount }}</div>
        </div>
        <div class="price" :class="{'highlight': totalPrice > 0}">￥{{ totalPrice }}</div>
        <div class="desc">另需配送费￥{{ deliveryPrice }}元</div>
      </div>
      <div class="content-right" @click.stop.prevent="pay">
        <div class="pay" :class="payClass">
          {{ payDesc }}
        </div>
      </div>
    </div>
    <div class="ball-container">
      <div
        v-for="(ball, index) in balls"
        :key="index"
        v-show="ball.show"
        class="ball"
        @transitionend="onBallTransitionEnd(index)"
      >
        <div class="inner inner-hook"></div>
      </div>
    </div>
    <transition name="fold">
      <div v-show="listShow" class="shopcart-list" @click.stop>
        <div class="list-header">
          <h1 class="title">购物车</h1>
          <span class="empty" @click="empty">清空</span>
        </div>
        <div ref="listContent" class="list-content">
          <ul>
            <li
              v-for="food in selectFoods"
              :key="food.id || `${food.name}-${food.price}`"
              class="food"
            >
              <span class="name">{{ food.name }}</span>
              <div class="price">
                <span>￥{{ (food.price * food.count).toFixed(2) }}</span>
              </div>
              <div class="cartcontrol-wrapper">
                <cartcontrol :food="food" @cart.add="drop"></cartcontrol>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </transition>
    <transition name="fade">
      <div v-show="listShow" class="list-mask" @click="hideList"></div>
    </transition>
  </div>
</template>

<script type="text/ecmascript-6">
  import BScroll from 'better-scroll';
  import cartcontrol from 'components/cartcontrol/cartcontrol';

  export default {
    name: 'Shopcart',
    components: {
      cartcontrol
    },
    props: {
      selectFoods: {
        type: Array,
        default() {
          return [];
        }
      },
      deliveryPrice: {
        type: Number,
        default: 0
      },
      minPrice: {
        type: Number,
        default: 0
      }
    },
    data() {
      return {
        balls: Array.from({ length: 5 }, () => ({ show: false })),
        dropBalls: [],
        fold: true,
        scroll: null
      };
    },
    computed: {
      totalPrice() {
        return this.selectFoods.reduce((total, food) => {
          return total + (food.price * food.count || 0);
        }, 0);
      },
      totalCount() {
        return this.selectFoods.reduce((count, food) => {
          return count + (food.count || 0);
        }, 0);
      },
      payDesc() {
        if (this.totalPrice === 0) {
          return `￥${this.minPrice}元起送`;
        }
        if (this.totalPrice < this.minPrice) {
          const diff = this.minPrice - this.totalPrice;
          return `还差￥${diff}元起送`;
        }
        return '去结算';
      },
      payClass() {
        return this.totalPrice < this.minPrice ? 'not-enough' : 'enough';
      },
      listShow() {
        if (!this.totalCount) {
          this.fold = true;
          return false;
        }
        const show = !this.fold;
        if (show) {
          this.$nextTick(() => this.refreshScroll());
        }
        return show;
      }
    },
    watch: {
      selectFoods: {
        deep: true,
        handler() {
          this.$nextTick(() => this.refreshScroll());
        }
      }
    },
    methods: {
      refreshScroll() {
        if (!this.$refs.listContent) {
          return;
        }
        if (!this.scroll) {
          this.scroll = new BScroll(this.$refs.listContent, {
            click: true
          });
        } else {
          this.scroll.refresh();
        }
      },
      drop(el) {
        const ball = this.balls.find(b => !b.show);
        if (ball) {
          ball.show = true;
          ball.el = el;
          this.dropBalls.push(ball);
        }
      },
      onBallTransitionEnd(index) {
        const ball = this.balls[index];
        if (ball.show && this.dropBalls[0] === ball) {
          ball.show = false;
          this.dropBalls.shift();
        }
      },
      toggleList() {
        if (this.totalCount === 0) {
          return;
        }
        this.fold = !this.fold;
      },
      hideList() {
        this.fold = true;
      },
      empty() {
        this.selectFoods.forEach((food) => {
          food.count = 0;
        });
      },
      pay() {
        if (this.totalPrice < this.minPrice) {
          return;
        }
        window.alert(`支付${this.totalPrice}元`);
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

<style lang="stylus" rel="stylesheet/stylus">
  @import "../../common/stylus/mixin.styl"

  .shopcart
    position: fixed
    left: 0
    bottom: 0
    z-index: 50
    width: 100%
    height: 48px

    .content
      display: flex
      background: #141d27
      font-size: 0
      color: rgba(255, 255, 255, 0.4)

      .content-left
        flex: 1

        .logo-wrapper
          display: inline-block
          vertical-align: top
          position: relative
          top: -10px
          margin: 0 12px
          padding: 6px
          width: 56px
          height: 56px
          box-sizing: border-box
          border-radius: 50%
          background: #141d27

          .logo
            width: 100%
            height: 100%
            border-radius: 50%
            text-align: center
            background: #2b343c
            transition: background 0.3s

            &.highlight
              background: rgb(0, 160, 220)

            .icon-shopping_cart
              line-height: 44px
              font-size: 24px
              color: #80858a
              transition: color 0.3s

              &.highlight
                color: #fff

          .num
            position: absolute
            top: 0
            right: 0
            width: 24px
            height: 16px
            line-height: 16px
            text-align: center
            border-radius: 16px
            font-size: 9px
            font-weight: 700
            color: #fff
            background: rgb(240, 20, 20)
            box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.4)

        .price
          display: inline-block
          vertical-align: top
          margin-top: 12px
          line-height: 24px
          padding-right: 12px
          box-sizing: border-box
          border-right: 1px solid rgba(255, 255, 255, 0.1)
          font-size: 16px
          font-weight: 700
          transition: color 0.3s

          &.highlight
            color: #fff

        .desc
          display: inline-block
          vertical-align: top
          margin: 12px 0 0 12px
          line-height: 24px
          font-size: 10px

      .content-right
        flex: 0 0 105px
        width: 105px

        .pay
          height: 48px
          line-height: 48px
          text-align: center
          font-size: 12px
          font-weight: 700
          cursor: pointer
          transition: background 0.3s

          &.not-enough
            background: #2b333b

          &.enough
            background: #00b43c
            color: #fff

    .ball-container
      .ball
        position: fixed
        left: 32px
        bottom: 22px
        z-index: 200
        transition: all 0.4s cubic-bezier(0.49, -0.29, 0.75, 0.41)

        .inner
          width: 16px
          height: 16px
          border-radius: 50%
          background: rgb(0, 160, 220)
          transition: all 0.4s linear

    .shopcart-list
      position: absolute
      left: 0
      top: 0
      z-index: -1
      width: 100%

      .list-header
        height: 40px
        line-height: 40px
        padding: 0 18px
        background: #f3f5f7
        border-bottom: 1px solid rgba(7, 17, 27, 0.1)

        .title
          float: left
          font-size: 14px
          color: rgb(7, 17, 27)
          margin: 0

        .empty
          float: right
          font-size: 12px
          color: rgb(0, 160, 220)
          cursor: pointer
          user-select: none

      .list-content
        padding: 0 18px
        max-height: 217px
        overflow: hidden
        background: #fff

        ul
          margin: 0
          padding: 0
          list-style: none

        .food
          position: relative
          padding: 12px 0
          box-sizing: border-box
          border-1px(rgba(7, 17, 27, 0.1))

          .name
            line-height: 24px
            font-size: 14px
            color: rgb(7, 17, 27)

          .price
            position: absolute
            right: 90px
            bottom: 12px
            line-height: 24px
            font-size: 14px
            font-weight: 700
            color: rgb(240, 20, 20)

          .cartcontrol-wrapper
            position: absolute
            right: 0
            bottom: 6px

  .list-mask
    position: fixed
    top: 0
    left: 0
    width: 100%
    height: 100%
    z-index: 40
    backdrop-filter: blur(10px)

  .fold-enter-active, .fold-leave-active
    transition: all 0.5s

  .fold-enter, .fold-leave-to
    transform: translate3d(0, -100%, 0)

  .fold-enter-to, .fold-leave
    transform: translate3d(0, 0, 0)

  .fade-enter-active, .fade-leave-active
    transition: all 0.5s

  .fade-enter, .fade-leave-to
    opacity: 0
    background: rgba(7, 17, 27, 0)

  .fade-enter-to, .fade-leave
    opacity: 1
    background: rgba(7, 17, 27, 0.6)
</style>
