<template>
    <div>
        <slot></slot>
    </div>
</template>

<style scoped>
div {
    background-color: var(--clr-ToastedCaramel);
    padding: .5em;
    height: fit-content;
    color: white;
    border-radius: 16px;
    padding: 1em;
    display: grid;
    gap: 1em;
    font-size: 1.2em;
    line-height: 1.5em;
}
</style>