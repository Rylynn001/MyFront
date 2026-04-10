<template>
  <div class="person">
    <h2>汽车信息：一辆{{car.brand}}车价值{{ car.price }}万</h2>
    <button @click="changePrice">修改汽车的价格</button>
    <br>
    <h2>游戏列表：</h2>
    <ul>
      <li v-for="g in games" :key="g.id">
        {{ g.name }}
      </li>
    </ul>
    <button @click="changeFirstGame">修改第一个游戏的名字</button>
  </div>
  <hr>
</template>

<script lang="ts" setup name="Person234">
  import {ref} from 'vue';
  //数据
  let car = ref({brand:'奔驰',price:100})
  let games = ref([
    {id: 'aysdytfsatr01',name:'王者荣耀'},
    {id: 'aysdytfsatr02',name:'原神'},
    {id: 'aysdytfsatr03',name:'三国志'},
  ])

  console.log(car)
  // 方法
  function changePrice(){
    car.value.price += 10
  }
  function changeFirstGame(){
    games.value[0]!.name = '六西格'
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