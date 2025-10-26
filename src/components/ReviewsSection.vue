<template>
    <section class="reviews">
        <div class="client__image">
            <img src="/ReviewsSection/client.png" alt="client" class="client__image-img">
            <img class="grid-big" src="/ReviewsSection/grid-big.png" alt="grid">
            <img class="grid-small" src="/ReviewsSection/grid-small.png" alt="grid">
            <img class="ellipse" src="/ReviewsSection/ellipse.png" alt="ellipse">
            <img class="square" src="/ReviewsSection/square.png" alt="square">
        </div>
        <div class="review__main">
            <div class="title">Testimonials by them</div>
            <div class="desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. <strong class="desc__client-name">-Joe Z</strong></div>
            <div class="review__manage">
                <button class="button__left button">
                    <img src="/ProductsSection/arrow.svg" alt="arrow" class="arrow__left">
                </button>
                <button class="button__right button">
                    <img src="/ProductsSection/arrow.svg" alt="arrow" class="arrow__right">
                </button>
            </div>
        </div>
    </section>
</template>

<script>
    export default {
        
    }
</script>

<style scoped>
    .reviews {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 118px;
    }

    .title {
        font-size: 36px;
        margin-bottom: 22px;
        font-weight: 500;
    }

    .desc {
        font-size: 24px;
        margin-bottom: 136px;
        max-width: 607px;
        color: #59616D;
        line-height: 1.4;
    }

    .desc__client-name {
        font-weight: 700;
    }

    .review__manage {
        display: flex;
        justify-content: flex-end;
        gap: 40px;
    }

    .button {
        width: 80px;
        height: 80px;
        background: #14213D;
        border-radius: 70px;
        border: 0;
        cursor: pointer;
    }

    .client__image {
        position: relative;
    }

    .client__image-img {
        position: relative;
        z-index: 2;
    }

    .grid-big {
        position: absolute;
        top: -62px;
        right: -93px;
    }

    .grid-small {
        position: absolute;
        top: -5px;
        right: -38px;
        z-index: 3;
    }

    .ellipse {
        position: absolute;
        bottom: 100px;
        right: -60px;
        z-index: 3;
    }

    .square {
        position: absolute;
        top: 130px;
        left: -45px;
    }

    .arrow__left {
        transform: rotate(-180deg);
    }
</style>