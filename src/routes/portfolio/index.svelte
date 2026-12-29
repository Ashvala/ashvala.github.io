<script context="module">
  import { base } from "$app/paths";
  import Nav from "$lib/Nav.svelte";
  export async function load({ fetch }) {
    const posts = await fetch(`${base}/portfolio/portfolio.json`).then((r) =>
      r.json()
    );
    return {
      props: { posts },
    };
  }
</script>

<script>
  export let posts;
</script>

<svelte:head>
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/gh/aymanbagabas/iosevka-fonts@v6.1.2/dist/iosevka/iosevka.min.css"
  />
</svelte:head>

<div class="container">
  <Nav />

  <div class="row">
    <div class="col">
      <h2>Portfolio</h2>
      {#each posts as post}
        <a href={`${base}/${post.portfolioslug}`}>
          <div class="portfolio_link" data-title={post.metadata.title}>
            {post.metadata.title}
          </div>
        </a>
      {/each}
    </div>
  </div>
</div>

<style>
  :global(body) {
    font-family: "Avenir", "Nunito", sans-serif;
  }

  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
  }

  .row {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .col {
    flex: 1;
    min-width: 0;
  }
  a h1 {
    text-decoration: None;
  }
  h1 {
    font-family: "Avenir", sans-serif;
    font-size: 3em;
    font-weight: 400;
    color: #aaa;
    text-decoration: none;
  }

  p {
    font-family: "Avenir", sans-serif;
    font-size: 0.95em;
    font-weight: 400;
    text-align: left;
  }

  h2 {
    font-family: "Avenir", sans-serif;
    margin-top: 1em;
    margin-bottom: 20px;
    color: white;
  }

  .portfolio_link {
    font-family: "Avenir", sans-serif;
    font-size: 1.1em;
    margin-bottom: 20px;
    margin-top: 20px;
    padding-top: 10px;
    padding-bottom: 10px;
    padding-left: 3px;
    text-decoration: none !important;
    color: #aaa;
  }

  .portfolio_link:hover {
    cursor: pointer;
    background-color: #666;
    color: white;
  }
</style>
