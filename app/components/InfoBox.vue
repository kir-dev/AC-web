<template>
    <div>
        <slot />
    </div>
</template>

<style scoped>
div {
    position: relative;
    padding: .5em;
    padding-left: calc(5px + 1em);
    height: fit-content;
    font-size: 1.2em;
    line-height: 1.5em;

}

div::before {
    content: "";
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    width: 5px;
    background-color: var(--clr-Cowhide);
}
</style>