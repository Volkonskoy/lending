<template>
    <section class="main">
        <h1 class="title">Go digital with us</h1>
        <p class="desc">We have designed hundreds of websites and helped improve their online performance through SEO, SEM and Social Media Marketing</p>
        <button class="button">See Portofolio</button>
        <img src="/MainSection/guy1.png" alt="guy" class="img__guy">
        <div class="experience">
            <h2 class="experience__title">We are experienced</h2>
            <p class="experience__desc">We have been around for a long time since 2010, thousands of products have been created, we are always here to provide new innovations for you</p>
            <img src="/MainSection/arrow.svg" alt="arrow" class="arrow__btn">
        </div>
    </section>
</template>

<script>
    export default {
        
    }
</script>

<style scoped>
    .main {
        height: 510px;
        border-radius: 35px;
        background-image: url('/MainSection/background.png');
        background-size: cover;
        background-repeat: no-repeat;
        padding-top: 200px;
        padding-left: 100px;
        position: relative;
        margin-bottom: 350px;
    }

    .title {
        font-size: 48px;
        font-weight: 700;
        color: white;
        margin-bottom: 18px;
    }

    .desc {
        color: white;
        max-width: 387px;
        margin-bottom: 18px;
        font-weight: 400;
    }

    .button {
        border: 0px;
        background: white;
        border-radius: 35px;
        padding: 15px 50px;
        font-size: 18px;
        font-weight: 500;
    }

    .img__guy {
        display: block;
        position: absolute;
        bottom: 0;
        right: 0;
        border-bottom-right-radius: 35px;
    }

    .experience {
        position: absolute;
        width: 1040px;
        height: 326px;
        border-radius: 35px;
        background: #14213D;
        bottom: -300px;
        left: 50%;
        transform: translateX(-50%);
        padding-top: 100px;
        padding-left: 47px;
        background-image: url('/MainSection/vector.png');
        background-size: cover;
        background-repeat: no-repeat;
    }

    .experience__title {
        font-size: 36px;
        color: white;
        margin-bottom: 30px;
        font-weight: 600;
    }

    .experience__desc {
        font-size: 18px;
        color: white;
        max-width: 930px;
    }

    .arrow__btn {
        position: absolute;
        bottom: 40px;
        right: 60px;
        cursor: pointer;
    }
</style>