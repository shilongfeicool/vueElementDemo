<template>
  <div class="goods">
    <!-- 菜单列表 -->
    <div class="menu-wrapper" ref="menuWrapper">
      <ul>
        <li
          v-for="(item, index) in goods"
          :key="`menu-${index}`"
          class="menu-item"
          :class="{ current: currentIndex === index }"
          @click="selectMenu(index, $event)"
        >
          <span class="text border-1px">
            <span
              v-if="item.type > 0"
              class="icon"
              :class="classMap[item.type]"
            ></span>
            {{ item.name }}
          </span>
        </li>
      </ul>
    </div>

    <!-- 食品列表 -->
    <div class="foods-wrapper" ref="foodsWrapper">
      <ul>
        <li
          v-for="(item, index) in goods"
          :key="`foods-${index}`"
          class="food-list food-list-hook"
        >
          <h1 class="title">{{ item.name }}</h1>
          <ul>
            <li
              v-for="food in item.foods"
              :key="`food-${food.id}`"
              class="food-item border-1px"
              @click="selectFood(food, $event)"
            >
              <div class="icon">
                <img width="57" height="57" :src="food.icon" :alt="food.name">
              </div>
              <div class="content">
                <h2 class="name">{{ food.name }}</h2>
                <p class="desc">{{ food.description }}</p>
                <div class="extra">
                  <span class="count">月售{{ food.sellCount }}份</span>
                  <span>好评率{{ food.rating }}%</span>
                </div>
                <div class="price">
                  <span class="now">￥{{ food.price }}</span>
                  <span
                    v-if="food.oldPrice"
                    class="old"
                  >
                    ￥{{ food.oldPrice }}
                  </span>
                </div>
                <div class="cartcontrol-wrapper">
                  <cartcontrol :food="food" @add="onAddFood"></cartcontrol>
                </div>
              </div>
            </li>
          </ul>
        </li>
      </ul>
    </div>

    <!-- 购物车 -->
    <shopcart
      ref="shopcart"
      :select-foods="selectFoods"
      :delivery-price="seller.deliveryPrice"
      :min-price="seller.minPrice"
    ></shopcart>
  </div>

  <!-- 食品详情 -->
  <food ref="food" :food="selectedFood"></food>
</template>

<script>
import BScroll from 'better-scroll';
import shopcart from 'components/shopcart/shopcart';
import cartcontrol from 'components/cartcontrol/cartcontrol';
import food from 'components/food/food';

const ERR_OK = 0;

export default {
  name: 'Goods',
  components: {
    shopcart,
    cartcontrol,
    food
  },
  props: {
    seller: {
      type: Object,
      required: true,
      validator(value) {
        return value && typeof value === 'object';
      }
    }
  },
  data() {
    return {
      goods: [],
      listHeight: [],
      scrollY: 0,
      selectedFood: {},
      classMap: ['decrease', 'discount', 'special', 'invoice', 'guarantee'],
      menuScroll: null,
      foodsScroll: null
    };
  },
  computed: {
    currentIndex() {
      for (let i = 0; i < this.listHeight.length; i++) {
        const height1 = this.listHeight[i];
        const height2 = this.listHeight[i + 1];
        if (!height2 || (this.scrollY >= height1 && this.scrollY < height2)) {
          return i;
        }
      }
      return 0;
    },
    selectFoods() {
      const foods = [];
      this.goods.forEach((good) => {
        if (good.foods && Array.isArray(good.foods)) {
          good.foods.forEach((food) => {
            if (food.count && food.count > 0) {
              foods.push(food);
            }
          });
        }
      });
      return foods;
    }
  },
  created() {
    this._fetchGoods();
  },
  mounted() {
    // 确保DOM已挂载再初始化滚动
    this.$nextTick(() => {
      this._initScroll();
      this._calculateHeight();
    });
  },
  beforeDestroy() {
    // 释放滚动实例，防止内存泄漏
    if (this.menuScroll) {
      this.menuScroll.destroy();
    }
    if (this.foodsScroll) {
      this.foodsScroll.destroy();
    }
  },
  methods: {
    _fetchGoods() {
      if (!this.$http) {
        console.error('HTTP service is not configured');
        return;
      }
      this.$http.get('/api/goods').then(
        (response) => {
          const data = response.body || response.data;
          if (data && data.errno === ERR_OK) {
            this.goods = data.data || [];
          }
        },
        (error) => {
          console.error('Failed to fetch goods:', error);
        }
      );
    },
    selectMenu(index, event) {
      if (!event._constructed) {
        return;
      }
      const foodList = this.$refs.foodsWrapper.getElementsByClassName('food-list-hook');
      if (foodList[index]) {
        this.foodsScroll.scrollToElement(foodList[index], 300);
      }
    },
    selectFood(food, event) {
      if (!event._constructed) {
        return;
      }
      this.selectedFood = food;
      this.$refs.food.show();
    },
    onAddFood(target) {
      // 体验优化，异步执行下落动画
      this._drop(target);
    },
    _drop(target) {
      this.$nextTick(() => {
        if (this.$refs.shopcart) {
          this.$refs.shopcart.drop(target);
        }
      });
    },
    _initScroll() {
      if (!this.$refs.menuWrapper || !this.$refs.foodsWrapper) {
        console.warn('Scroll containers are not ready');
        return;
      }

      this.menuScroll = new BScroll(this.$refs.menuWrapper, {
        click: true
      });

      this.foodsScroll = new BScroll(this.$refs.foodsWrapper, {
        click: true,
        probeType: 3
      });

      this.foodsScroll.on('scroll', (pos) => {
        this.scrollY = Math.abs(Math.round(pos.y));
      });
    },
    _calculateHeight() {
      const foodList = this.$refs.foodsWrapper.getElementsByClassName('food-list-hook');
      let height = 0;
      this.listHeight = [height];
      
      for (let i = 0; i < foodList.length; i++) {
        const item = foodList[i];
        height += item.clientHeight;
        this.listHeight.push(height);
      }
    }
  }
};
</script>

<style lang="stylus" rel="stylesheet/stylus">
@import "../../common/stylus/mixin.styl"

.goods
  display: flex
  position: absolute
  top: 174px
  bottom: 46px
  width: 100%
  overflow: hidden

  .menu-wrapper
    flex: 0 0 80px
    width: 80px
    background: #f3f5f7

    .menu-item
      display: table
      height: 54px
      width: 56px
      padding: 0 12px
      line-height: 14px
      cursor: pointer
      transition: all 0.3s

      &.current
        position: relative
        z-index: 10
        margin-top: -1px
        background: #fff
        font-weight: 700

        .text
          border-none()

      .icon
        display: inline-block
        vertical-align: top
        width: 12px
        height: 12px
        margin-right: 2px
        background-size: 12px 12px
        background-repeat: no-repeat

        &.decrease
          bg-image('decrease_3')

        &.discount
          bg-image('discount_3')

        &.guarantee
          bg-image('guarantee_3')

        &.invoice
          bg-image('invoice_3')

        &.special
          bg-image('special_3')

      .text
        display: table-cell
        width: 56px
        vertical-align: middle
        border-1px(rgba(7, 17, 27, 0.1))
        font-size: 12px

  .foods-wrapper
    flex: 1

    .title
      padding-left: 14px
      height: 26px
      line-height: 26px
      border-left: 2px solid #d9dde1
      font-size: 12px
      color: rgb(147, 153, 159)
      background: #f3f5f7

    .food-item
      display: flex
      margin: 18px
      padding-bottom: 18px
      border-1px(rgba(7, 17, 27, 0.1))
      cursor: pointer
      transition: all 0.3s

      &:last-child
        border-none()
        margin-bottom: 0

      .icon
        flex: 0 0 57px
        margin-right: 10px

      .content
        flex: 1

        .name
          margin: 2px 0 8px 0
          height: 14px
          line-height: 14px
          font-size: 14px
          color: rgb(7, 17, 27)

        .desc, .extra
          line-height: 10px
          font-size: 10px
          color: rgb(147, 153, 159)

        .desc
          line-height: 12px
          margin-bottom: 8px

        .extra
          .count
            margin-right: 12px

        .price
          font-weight: 700
          line-height: 24px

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
          right: 0
          bottom: 12px
</style>
