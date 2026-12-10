<template>
  <main>
    <NuxtRouteAnnouncer />
    <NavBar id="nav-bar" />
    <div id="main-content">

      <InfoBox id="info-box">
        <p>
          Az AC Studio & Live a Simonyi Károly Szakkollégium rendezvényhangosítással, fénytechinkával, technikai
          lebonyolítással és stúdiós hangfelvétellel foglalkozó köre. Otthonunk a Schönherz Kollégium.
        </p>
      </InfoBox>

      <NoteBox id="note-box">
        <h2>Tanfolyam</h2>
        <p>
          Az AC tanfolyam alatt betekintést nyerhetsz a rendezvénytechnika szerteágazó világába. Többek között a
          következő
          témákról tanulhatsz: hangtechnika, elektroakusztika, equalizerek, dinamikaszabályzók, effektek, keverőpultok,
          rendszertechnika, stúdiós felvételkészítés, fénytechnika és vizuális effektek.
        </p>
        <Button>Jelentkezés</Button>
      </NoteBox>
    </div>
    <div id="thingsWeDo">
      <img class="wave" src="/img/wave1.svg" alt="">
      <div id="thingsWeDoContent">
        <Frame>
        <h2>Hangtechnika</h2>
        <p>
          asdsad
        </p>
      </Frame>
      <Frame>
        <h2>Fénytechnika</h2>
        <p>
          asdsad
        </p>
      </Frame>
      <Frame>
        <h2>Stúdió</h2>
        <p>
          asdsad
        </p>
      </Frame>
      </div>
    </div>

  </main>
</template>

<style scoped>
main {
  display: grid;
  grid-template-rows: min-content 1fr;
  gap: 2em;
  justify-items: center;
  min-height: 100vh;
  background-color: var(--clr-GoldenBatter);
  padding-top: 2em;
}

#nav-bar {
  place-self: center;
  width: 60%;

}

#main-content {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-rows: repeat(4, min-content);
  gap: 2em;
  width: 50%;
}

#note-box {
  button {
    place-self: center;
  }
}

#thingsWeDo {
  background-color: var(--clr-SpicedWine);
  display: grid;
  gap: 2em;
  justify-items: center;
  width: 100%;
  padding-bottom: 2em;
}

#thingsWeDoContent {
  width: 70%;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2em;
 > * {
  width: 30em;
 }
}


.wave {
  width: 100%;
  background: linear-gradient(to bottom, var(--clr-GoldenBatter) 90%, var(--clr-SpicedWine));

}
</style>
