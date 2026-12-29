<script context="module">
  import { base } from "$app/paths";
  import Nav from "$lib/Nav.svelte";

  export async function load({ page, fetch }) {
    const slug = page.params.portfolioslug;
    const post = await fetch(`${base}/portfolio/${slug}.json`).then((r) =>
      r.json()
    );
    return {
      props: { post },
    };
  }
</script>

<script>
  export let post;
  console.log(post.metadata.Tech);
  export let tech = post.metadata.Tech;
</script>

<svelte:head>
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/gh/aymanbagabas/iosevka-fonts@v6.1.2/dist/iosevka/iosevka.min.css"
  />
  <title>{post.metadata.title}</title>
</svelte:head>

<div class="container">
  <Nav />
  <div class="row">
    <h1 class="title">{post.metadata.title}</h1>
    <div class="portfolio_tech">
      {#each tech as techItem}
        <div class="portfolio_meta_tech_item">
          {techItem}
        </div>
      {/each}
    </div>
    <div class="post_content">
      {@html post.content}
    </div>
  </div>
</div>

<style lang="scss">
  @import url("https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,200;0,300;0,400;1,200;1,300&display=swap");

  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
  }

  .row {
    display: flex;
    flex-wrap: wrap;
    flex-direction: column;
  }

  :global(body) {
    font-family: "Avenir", "Nunito", sans-serif;
  }
  h1.title {
    margin-bottom: 10px;
    color: #eee;
  }

  a {
    text-decoration: none;
    color: #666;
  }

  .post_content {
    margin-top: 1em;
    line-height: 1.5em;
    font-family: "Nunito";
    font-size: 1.1em;
    color: #ddd;
  }
  .post_content :global(a) {
    color: var(--link, #0b6f91);
  }
  .portfolio_meta_tech_item {
    display: inline-block;
    margin-right: 1em;
    padding: 6px;
    background: var(--tag, #222);
    color: white;
    border-radius: 5px;
    margin-bottom: 1em;
  }
</style>
