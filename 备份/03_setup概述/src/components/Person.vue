<template>
  <div class="person">
    <h2>姓名:{{ name }}</h2>
    <h2>年龄:{{ age }}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="showTel">查看联系方式</button>
  </div>
</template>

<script lang="ts">
  export default {
    name:'persion',
    setup() {
      //console.log('@@',this) //setup中this是undefined
      //数据
      let name = '张三'
      let age = 18
      let tel = '12345667787'

      //方法
      function changeName (){
        console.log(1)
        name = 'zhang-san'
      }
      function changeAge (){
        console.log(2)
        age+=1
      }
      function showTel (){
        console.log(3)
        alert(tel)
      }

      return {name,age,changeName,changeAge,showTel}
    }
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
</style>