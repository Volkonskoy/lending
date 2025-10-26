<template>
    <footer class="footer">
        <div class="info">
            <img src="/Footer/logo.svg" alt="logo" class="logo">
            <div class="info__slogan">Go digital with us</div>
            <address class="info__address">50 Raya Building</address>
            <p class="info__phone">Call us: 123-456-678</p>
            <div class="copyright">Copyright © 2021 Steelthemes. All Rights Reserved.</div>
        </div>
        <nav class="nav__links">
            <div class="company">
                <h3 class="company__title title">Company</h3>
                <ul>
                    <li class="li"><a class="link" href="">About</a></li>
                    <li class="li"><a class="link" href="">Blog</a></li>
                    <li class="li"><a class="link" href="">Gallery</a></li>
                    <li class="li"><a class="link" href="">Contact</a></li>
                </ul>
            </div>
            <div class="social_media">
                <h3 class="media__title title">Social Media</h3>
                <ul>
                    <li class="li"><a class="link" href="">Facebook</a></li>
                    <li class="li"><a class="link" href="">Instagram</a></li>
                    <li class="li"><a class="link" href="">Twitter</a></li>
                </ul>
            </div>
        </nav>
        <img class="square" src="/Footer/grid-square.png" alt="grid-square">
        <div class="figures-top">
            <img class="grid-ellipse" src="/Footer/grid-ellipse.png" alt="grid-ellipse">
            <img class="rectangle-white" src="/Footer/rectangle-white.png" alt="rectangle-white">
        </div>
        <div class="figures-bottom">
            <img class="border" src="/Footer/border.png" alt="border">
            <img class="rectangle-black" src="/Footer/rectangle-black.png" alt="rectangle-black">
        </div>
    </footer>
</template>

<script>
    export default {
        
    }
</script>

<style scoped>
    .footer {
        height: 491px;
        background-image: url('/Footer/background.png');
        background-size: cover;
        background-repeat: no-repeat;
        padding-top: 69px;
        padding-left: 27px;
        padding-bottom: 31px;
        padding-right: 163px;
        border-radius: 35px;
        margin-bottom: 46px;
        display: flex;
        justify-content: space-between;
        position: relative;
    }

    .info {
        font-size: 18px;
    }

    .logo {
        margin-bottom: 40px;
    }

    .info__slogan {
        margin-bottom: 30px;
    }

    .info__phone {
        margin-bottom: 263px;
    }

    .nav__links {
        display: flex;
        gap: 64px;
    }

    .link {
        text-decoration: none;
        color: black;
        font-size: 20px;
    }

    .li {
        margin-bottom: 24px;
    }

    .title {
        margin-bottom: 24px;
        font-size: 20px;
        font-weight: 800;
    }

    .square {
        position: absolute;
        bottom: 120px;
        left: -40px;
    }

    .figures-top {
        position: absolute;
        top: 60px;
        right: 0;
    }

    .rectangle-white {
        position: absolute;
        left: -30px;
        top: -20px;
    }

    .figures-bottom {
        position: absolute;
        bottom: 0;
        right: 0;
    }

    .rectangle-black {
        position: absolute;
        left: -50px;
        top: 50%;
        transform: translateY(-50%);
    }

    .border {
        position: relative;
        z-index: 2;
    }
</style>