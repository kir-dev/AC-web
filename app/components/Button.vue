<template>
    <button>
      <slot />
    </button>
</template>

<style scoped>
button {
  background-color: var(--clr-Oliveharvest);
  border: none;
  border-radius: 16px;
  color: white;
  padding: 1em 1.25em;
  cursor: pointer;
  box-shadow: 0px 4px 12px 0px rgb(0 0 0 / 20%);
  transition:  .3s;
  font-weight: bold;
  width: fit-content;

 &:hover,
&:focus {
    filter: brightness(1.1);
  box-shadow: 0px 7px 12px 0px rgb(0 0 0 / 20%);

  }

  &:active {
    filter: brightness(1);
  box-shadow: 0px 0px 0px 0px rgb(0 0 0 / 12%), 0px -4px 12px 0px rgb(0 0 0 / 40%) inset;

  }
}
</style>