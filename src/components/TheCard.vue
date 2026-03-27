<script setup >
    import {defineProps} from 'vue'
    const props = defineProps({
        id: Number,
        img: String,
        title:String, 
        price: Number,
    });
</script>

<template>
    
    <div class="cart-tovar">
        <img :src="img" alt="">
        <span>{{ title }}</span>
        <p>{{ price }}</p>
        <button>купить</button>
    </div>
    
   
</template>


<style scoped>
.cart-tovar{
    padding: 20px;
    border: 2px solid black;
}
button{
    width: 100%;
    color: white;
    background: black;
    border-radius: 3px;
    cursor: pointer;
    padding: 12px;
}

</style>
