<template>
    <section class="about">
        <div class="about__text">
            <h1 class="title">How does our process work?</h1>
            <p class="desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
            <button class="button">See Details</button>
        </div>
        <div class="about__images">
            <div class="about__images-item">
                <img src="/AboutSection/pen.png" alt="pen" class="about__img">
            </div>
            <div class="about__images-item">
                <img src="/AboutSection/laptop.png" alt="laptop" class="about__img">
                <img class="ellipse" src="/AboutSection/ellipse.png" alt="ellipse">
            </div>
            <div class="about__images-item">
                <img src="/AboutSection/talk.png" alt="talk" class="about__img">
                <img class="oval" src="/AboutSection/oval.png" alt="oval">
            </div>
            <div class="about__images-item">
                <img src="/AboutSection/computer.png" alt="computer" class="about__img about__img-computer">
                <img class="grid" src="/AboutSection/grid.png" alt="grid">
            </div>
        </div>
    </section>
</template>

<script>
    export default {
        
    }
</script>

<style scoped>
    .about {
        display: flex;
        gap: 120px;
        align-items: center;
        margin-bottom: 200px;
    }

    .title {
        font-size: 36px;
        margin-bottom: 52px;
        font-weight: 500;
    }

    .desc {
        font-size: 18px;
        margin-bottom: 60px;
        max-width: 485px;
    }

    .button {
        color: white;
        padding: 18px 70px;
        font-size: 22px;
        border-radius: 35px;
        background: #14213D;
        border: 0;
    }

    .about__images {
        display: grid;
        grid-template-columns: 1fr 1fr;
        grid-template-rows: auto auto;
        gap: 22px;
    }

    .about__images-item {
        position: relative;
    }

    .ellipse {
        position: absolute;
        top: -35px;
        right: -35px;
    }

    .oval {
        position: absolute;
        top: 50px;
        left: -60px;
    }

    .about__img-computer {
        position: relative;
        z-index: 50;
    }

    .grid {
        position: absolute;
        bottom: -80px;
        right: -47px;
    }
</style>