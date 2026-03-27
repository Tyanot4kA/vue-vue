<script setup>
    import { ref } from 'vue';
    import TheCard from '../components/TheCard.vue';
    const array = ref([
        {
            id: 1,
            img: "https://avatars.mds.yandex.net/i?id=9a6c383d773c11274418a1370751ff956c3fe33e-3844047-images-thumbs&n=13",
            title: 100 ,
            price : 100,
        },
        {
            id: 2,
            img: "https://avatars.mds.yandex.net/i?id=9a6c383d773c11274418a1370751ff956c3fe33e-3844047-images-thumbs&n=13",
            title: 200 ,
            price : 200,
        },
        {
            id: 3,
            img: "https://avatars.mds.yandex.net/i?id=9a6c383d773c11274418a1370751ff956c3fe33e-3844047-images-thumbs&n=13",
            title: 300 ,
            price : 300,
        },

    ])
</script>


<template>
    <div class="tovar">
        <TheCard
            v-for="el in array"
            :key = "el.id"
            :img= "el.img"
            :title= "el.title"
            :price= "el.price"
        />
    </div>
</template>

<style>
.tovar{
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
</style>
