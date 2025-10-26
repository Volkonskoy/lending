<template>
    <section class="help">
        <div class="help__img">
            <img src="/HelpSection/background.png" alt="background">
            <img class="grid" src="/HelpSection/grid.png" alt="grid">
            <img class="ellipse" src="/HelpSection/ellipse.png" alt="grid">
        </div>
        <div class="help__about">
            <p class="title">Who We Help</p>
            <h1 class="title-main">Specific challenges require specific solutions</h1>
            <p class="desc">Some of the industries our digital agency specialises in</p>
            <div class="help__items">
                <item v-for="item in items" :key="item.id" :item="item"></item>
            </div>
        </div>
    </section>
</template>

<script>
    import Item from './Item.vue';
    export default {
        data() {
            return {
                items: [
                    {id: 1, title: 'Web & Mobile Apps', desc: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', img: 'web'},
                    {id: 2, title: 'Design Services', desc: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', img: 'design'},
                    {id: 3, title: 'SEO', desc: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', img: 'seo'},
                    {id: 4, title: 'Security Tester', desc: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', img: 'security'}
                ]
            }
        },
        components: {
            Item
        }
    }
</script>

<style scoped>
    .help {
        display: flex;
        gap: 90px;
        align-items: center;
        margin-bottom: 150px;
    }

    .help__img {
        position: relative;
    }

    .title {
        font-size: 18px;
        margin-bottom: 14px;
    }

    .title-main {
        font-size: 36px;
        margin-bottom: 14px;
        line-height: 1.2;
        font-weight: 500;
    }

    .desc {
        font-size: 18px;
        color: gray;
        margin-bottom: 74px;
    }

    .help__items {
        display: grid;
        grid-template-columns: 1fr 1fr;
        grid-template-rows: auto auto;
        gap: 86px;
    }

    .grid {
        position: absolute;
        right: -35px;
        top: -25px;
    }

    .ellipse {
        position: absolute;
        left: -20px;
        top: 50%;
        transform: translateY(-50%);
    }
</style>