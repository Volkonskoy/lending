<template>
    <div class="item">
        <div class="item__head">
            <img class="item__logo" :src="`/HelpSection/${item.img}.svg`" alt="web">
            <h2 class="item__title">{{item.title}}</h2>
        </div>
        <p class="item__desc">{{ item.desc }}</p>
    </div>
</template>

<script>
    export default {
        props: {
            item: {
                type: Object,
                required: true
            }
        }
    }
</script>

<style scoped>
    .item__head {
        display: flex;
        align-items: center;
        gap: 15px;
        margin-bottom: 18px;
    }

    .item__title {
        font-size: 16px;
        font-weight: 500;
    }

    .item__desc {
        font-size: 18px;
    }
</style>