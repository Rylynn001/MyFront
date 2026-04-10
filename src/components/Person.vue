<template>
  <div class="person">
    <h2>汽车信息：一辆{{car.brand}}车价值{{ car.price }}万</h2>
    <button @click="changePrice">修改汽车的价格</button>
    <button @click="changeBrand">修改汽车的品牌</button>
    <button @click="changeCar">修改汽车</button>
    <hr>
    <h2>当前求和为：{{ sum }}</h2>
    <button @click='changeSum'>点我sum+1</button>
  </div>
  <hr>
</template>

<script lang="ts" setup name="Person234">
  import {ref} from 'vue';
  import { reactive } from 'vue';
  //数据
  let car = reactive({brand:'奔驰',price:100})
  let sum = ref(0)

  console.log(car)
  // 方法
  function changePrice(){
    car.price += 10
  }
  function changeSum(){
    sum.value+=1
  }
  function changeBrand(){
    car.brand = 'ssss'
  }
  function changeCar(){
    // car = {brand:'压低',price:1}
    Object.assign(car,{brand:'压低',price:1})
  }
</script>

<style scoped>
  .person {
    background-color: skyblue;
    box-shadow: 0 0 10px;
    border-radius: 10px;
    padding: 20px;
  }
  button {
    margin: 0 10px;
  }
  li {
    font-size: 20px;
  }
</style>