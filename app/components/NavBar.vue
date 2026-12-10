<template>
    <div>
        <img src="/img/AC.svg" alt="Logo"/>
        <section>
            <NuxtLink to="/contacts">Kontaktok</NuxtLink>
            <NuxtLink to="/comission">Felkérés</NuxtLink>
        </section>
    </div>
</template>

<style scoped>
div {
    background-color: var(--clr-Cowhide);
    padding: 1em 2em;
    border-radius: 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  box-shadow: 0px 4px 12px 0px rgb(0 0 0 / 20%);

}

img {
    height: 3em;
}

section {
    display: flex;
    gap: 1em;
    align-items: center;

    & a {
        color: var(--clr-GoldenBatter);
        text-decoration: none;
        font-weight: bold;
        font-size: 1.2em;

        &:hover, &:focus {
            text-decoration: underline;
        }
        &:active {
            color: var(--clr-SpicedWine);
        }
    }
}

</style>

