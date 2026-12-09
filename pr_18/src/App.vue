<script setup lang="js">
import { ref } from "vue";

let price = 2499;
let quantity = ref(1);
function increase(){
  quantity.value ++;
}
function decrease(){
  if(quantity.value >= 1){
    quantity.value --;
  }
}
function reset(){
  quantity.value = 1;
}
</script>

<template>
<main class="shop">
  <h1>Vue shop</h1>
  <article class="product-card">
    <img src = "./assets/images/1.jpg" alt="Headphones">
    <h2>Headphones</h2>
    <p class = "description">Bluetooth 5.4, 40 hours of work</p>
    <p class = "price">2499grn</p>
    <div class = 'quantity'>
      <span >Quantity</span>
      <button type = "button" @click = 'decrease'>-</button>
      <span class = 'number' >{{quantity}}</span>
      <button type = "button" @click = 'increase'>+</button>
    </div>
    <p class = 'total'>Price: {{price * quantity}}</p>
    <button type = "button" class = "reset" @click = 'reset'>Reset</button>
  </article>
</main>
</template>

<style scoped>
*{
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body{
  background: #efb3b3;
  color: #1e0606;
}
.shop{
  max-width: 420px;
  margin: 40px auto;
  padding: 0 15px;
}
h1{
  text-align: center;
  color: #1e0606;
  margin-bottom: 20px;
}
.product-card{
  padding: 20px;
  background: #ffffff;
  border-radius: 10px;
  box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19);
}
.product-card img{
  width: 100%;
  height: 220px;
  object-fit: contain;
  border-radius: 10px;
}
h2{
  font-size: 25px;
  margin: 20px 0 10px 0;
}
.description{
  color: #1e0606;
}
.price{
  font-size: 25px;
  font-weight: bold;
}
.quantity{
  display: flex;
  align-items: center;
  gap: 15px;
}
.quantity span:first-child{
  margin-right: auto;
}
button{
  border: 0;
  border-radius: 5px;
  background: #7a5959;
  color: #fff;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  padding: 10px 15px;
}
button:hover{
  background: #553e3e;
}
.number{
  min-width: 25px;
  text-align: center;
  font-weight: bold;
}
.total{
  border-top: 1px solid #efb3b3;
  padding: 15px 0;
  margin: 15px 0;
  font-weight: bold;
  color: #1e0606;
}
.reset{
  width: 100%;
  background: #7e3a3a;
}
</style>
