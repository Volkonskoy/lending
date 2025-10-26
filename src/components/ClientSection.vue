<template>
    <section class="clients">
        <h1 class="title">Client</h1>
        <p class="desc">Using Our Experience To Make Your Digital Experience Brighter</p>
        <div class="companies">
            <img src="/ClientsSection/microsoft1.png" alt="microsoft" class="company__logo">
            <img src="/ClientsSection/google1.png" alt="google" class="company__logo">
            <img src="/ClientsSection/amazon.png" alt="amazon" class="company__logo">
        </div>
    </section>
</template>

<script>
    export default {
        
    }
</script>

<style scoped>
    .clients {
        display: flex;
        flex-direction: column;
        align-items: center;
        margin-bottom: 145px;
    }

    .title {
        font-size: 36px;
        margin-bottom: 25px;
        font-weight: 500;
        color: #303948;
    }

    .desc {
        font-size: 18px;
        margin-bottom: 60px;
    }

    .companies {
        display: flex;
        gap: 27px;
        align-items: center;
    }
</style>