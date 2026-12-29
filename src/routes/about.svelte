<script>
  import { base } from "$app/paths";
  import Nav from "$lib/Nav.svelte";
</script>

<svelte:head>
  <title>About | Ashvala Vinay</title>
</svelte:head>

<div class="about">
  <Nav />

  <h2>About</h2>
  <p>
    I am a co-founder of <a href="https://nonety.pe">NoneType Computing</a>,
    which I helped start in 2025. We build tools for musical and computational
    thought.
  </p>

  <h3>Research</h3>
  <p>
    I have a PhD in Music Technology from Georgia Tech, with a minor in Machine
    Learning, advised by Prof. Alexander Lerch. My dissertation work was on
    evaluation metrics for neural audio synthesizers. Along the way I worked
    with Prof. Grace Leslie in the Brain Music Lab on audio, EEG and other
    physiological data, and on sound recommendations for EarSketch, a platform
    that teaches programming through music. In 2023 I taught a course on audio
    content analysis. I also have a Masters in Music Technology from Georgia
    Tech.
  </p>

  <h3>Before that</h3>
  <p>
    I graduated from Berklee College of Music in 2016 with a degree in
    Electronic Production and Design. While I was there I worked on Muse, an
    ambient music generator by Boulanger Labs and BT. I then co-founded LiveAds,
    which made interactive overlays for livestreams, and built a property search
    engine at Keyo.
  </p>

  <p>
    There is more in my <a href="{base}/portfolio">portfolio</a> and
    <a href="{base}/cv">CV</a>.
  </p>
</div>

<style>
  .about {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px 3rem;
    color: #111;
    font-family: "Merriweather", "Avenir";
  }

  .about > p {
    max-width: 42rem;
    line-height: 1.6;
  }

  h3 {
    font-size: 1.2em;
    margin-top: 2rem;
  }

  p a {
    color: #0b6f91;
  }
</style>
