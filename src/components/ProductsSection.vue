<template>
    <section class="products">
        <div class="products__header">
            <div class="header__text">
                <h1 class="title">Our Product</h1>
                <h2 class="title-main">We’ll let our work speak for itself</h2>
                <p class="desc">Ut enim ad minim veniam, quis nostrud exercitation ullamco</p>
            </div>
            <div class="header__manage">
                <button class="button__left button">
                    <img src="/ProductsSection/arrow.svg" alt="arrow" class="arrow__left">
                </button>
                <button class="button__right button">
                    <img src="/ProductsSection/arrow.svg" alt="arrow" class="arrow__right">
                </button>
            </div>
        </div>
        <div class="products__content">
            <div class="item">
                <img src="/ProductsSection/web.png" alt="web" class="item__img">
                <h2 class="item__title">PT. ABCDE</h2>
                <p class="item__desc">Web Development</p>
                <button class="item__button">See Details</button>
            </div>
            <div class="item">
                <img src="/ProductsSection/seo.png" alt="seo" class="item__img">
                <h2 class="item__title">Rose Wood</h2>
                <p class="item__desc">SEO</p>
                <button class="item__button">See Details</button>
            </div>
            <div class="item">
                <img src="/ProductsSection/presentation.png" alt="presentation" class="item__img">
                <h2 class="item__title">CoSpace</h2>
                <p class="item__desc">Presentation Template</p>
                <button class="item__button">See Details</button>
            </div>
        </div>
    </section>
</template>

<script>
    export default {
        
    }
</script>

<style scoped>
    .products {
        margin-bottom: 227px;
    }

    .products__header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 94px;
    }

    .title {
        font-size: 18px;
        margin-bottom: 14px;
        color: #303948;
    }

    .title-main {
        font-size: 36px;
        margin-bottom: 14px;
        font-weight: 500;
    }

    .desc {
        font-size: 18px;
        color: #303948;
    }

    .header__manage {
        display: flex;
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

    .products__content {
        display: flex;
        justify-content: center;
        gap: 107px;
    }

    .item {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .item__img {
        margin-bottom: 36px;
    }

    .item__title {
        font-size: 36px;
        margin-bottom: 14px;
        font-weight: 500;
    }

    .item__desc {
        font-size: 18px;
        margin-bottom: 36px;
        color: #59616D;
    }

    .item__button {
        padding: 18px 70px;
        background: #14213D;
        color: white;
        font-size: 22px;
        border-radius: 35px;
        border: 0;
        cursor: pointer;
    }

    .arrow__left {
        transform: rotate(-180deg);
    }
</style>