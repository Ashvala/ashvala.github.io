<script context="module">
  import { base } from "$app/paths";
  import Nav from "$lib/Nav.svelte";
  export async function load({ fetch }) {
    const posts = await fetch(`${base}/blog/blog.json`).then((r) => r.json());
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

  <header class="blog-header">
    <h1>Blog</h1>
  </header>

  <div class="posts-list">
    {#each posts as post}
      {#if post.metadata.draft !== true}
        <a href={`${base}/${post.slug}`} class="post-card">
          <span class="post-date">{post.metadata.date}</span>
          <h2 class="post-title">{post.metadata.title}</h2>
          <p class="post-excerpt">{post.metadata.excerpt}</p>
        </a>
      {/if}
    {/each}
  </div>
</div>

<style>
  :global(body) {
    font-family: "Merriweather", "Avenir";
  }

  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
  }

  .blog-header {
    margin-top: 20px;
    margin-bottom: 20px;
  }

  .blog-header h1 {
    font-family: "Merriweather", "Avenir";
    font-size: 3em;
    font-weight: 400;
    color: var(--ink, #111);
    margin: 0;
  }

  .posts-list {
    margin-top: 2em;
  }

  .post-card {
    display: block;
    padding: 1em 0;
    text-decoration: none;
    border-bottom: 1px solid var(--rule, #afafaf);
  }

  .post-card:hover .post-title {
    color: #0CA7DB;
  }

  .post-date {
    font-size: 0.85em;
    color: var(--faint, #888);
  }

  .post-title {
    font-family: "Merriweather", "Avenir";
    font-size: 1.3em;
    font-weight: 400;
    color: var(--ink, #111);
    margin: 0.25em 0 0.5em;
  }

  .post-excerpt {
    font-size: 0.95em;
    color: var(--muted, #555);
    margin: 0;
  }

  @media (max-width: 768px) {
    .blog-header h1 {
      font-size: 1.8em;
    }

    .post-title {
      font-size: 1.1em;
    }
  }
</style>
