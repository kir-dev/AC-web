<template>
    <div class="frame">
        <div class="text">
            <slot>AC</slot>
        </div>
        <div class="image">
            <img :src="wave" alt="wave"/>

        </div>
    </div>
</template>

<script setup>
const wave = `/img/wave(${Math.floor(Math.random() * 3) + 2}).svg`
</script>

<style scoped>
.frame {
    background-color: var(--clr-GoldenBatter);
    border-radius: 16px;
    box-shadow: 0px 4px 12px 0px rgb(0 0 0 / 20%);
    width: fit-content;
    aspect-ratio: 16/9;
    display: grid;
    grid-template-rows: 1fr;
    grid-template-columns: 1fr 1fr;
    overflow: hidden;
}
.text {
    background-color: var(--clr-Oliveharvest);
    padding: 1em; 
    
}
.image{
    display: flex;
    
}
</style>