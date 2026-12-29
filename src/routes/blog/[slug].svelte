<script context="module">
  import { base } from "$app/paths";
  import Nav from "$lib/Nav.svelte";

  export async function load({ page, fetch }) {
    const slug = page.params.slug;
    const post = await fetch(`${base}/blog/${slug}.json`).then((r) => r.json());
    return {
      props: { post },
    };
  }
</script>

<script>
  export let post;
  import { onMount } from "svelte";
  let date = post.metadata.date.toUpperCase();
  onMount(() => {
    // typeset
    MathJax.typeset();
  });
</script>

<svelte:head>
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/gh/aymanbagabas/iosevka-fonts@v6.1.2/dist/iosevka/iosevka.min.css"
  />
  <title>{post.metadata.title}</title>

  <script>
    MathJax = {
      tex: {
        inlineMath: [
          ["$", "$"],
          ["\\(", "\\)"],
        ],
      },
    };
  </script>
  <script
    id="MathJax-script"
    async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js">
  </script>
</svelte:head>

<div class="container">
  <Nav />
  <article class="post">
    <header class="post-header">
      <a href="/blog" class="back-link">
        <span>&larr;</span> All posts
      </a>
      <h1 class="title">{post.metadata.title}</h1>
      <time class="date">{date}</time>
    </header>
    <div class="post_content">
      {@html post.content}
    </div>
  </article>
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

  .post {
    margin-top: 1rem;
  }

  .post-header {
    margin-bottom: 2rem;
    padding-bottom: 1.5rem;
    border-bottom: 1px solid var(--rule, #e0e0e0);
  }

  .back-link {
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
    font-size: 0.9rem;
    color: var(--muted, #666);
    text-decoration: none;
    margin-bottom: 1rem;
    transition: color 0.2s ease;
  }

  .back-link:hover {
    color: #0CA7DB;
  }

  .back-link span {
    font-size: 1.1em;
  }

  h1.title {
    font-family: "Merriweather", "Avenir";
    font-size: 2.5em;
    font-weight: 400;
    color: var(--ink, #111);
    margin: 0 0 0.5rem;
    line-height: 1.2;
  }

  .date {
    display: block;
    font-size: 0.9rem;
    color: var(--faint, #888);
    text-transform: uppercase;
    letter-spacing: 0.03em;
  }

  .post_content {
    margin-top: 2em;
    font-family: "Merriweather", "Avenir";
    font-size: 1.1em;
    line-height: 1.8;
    color: var(--ink-soft, #222);
  }

  .post_content :global(a) {
    color: var(--link, #0b6f91);
  }

  .post_content p {
    font-size: 0.95em;
    font-weight: 400;
    text-align: left;
  }

  .post_content h2,
  .post_content h3,
  .post_content h4 {
    margin-top: 1.5em;
    margin-bottom: 0.5em;
    color: var(--ink, #111);
  }

  .post_content code {
    font-family: "Iosevka Web", "SF Mono", Consolas, monospace;
    font-size: 0.9em;
    background: var(--code, #f4f4f4);
    padding: 0.15em 0.4em;
    border-radius: 3px;
  }

  .post_content pre {
    background: var(--code, #f8f8f8);
    padding: 1rem;
    border-radius: 6px;
    overflow-x: auto;
  }

  .post_content pre code {
    background: none;
    padding: 0;
  }

  .post_content blockquote {
    border-left: 3px solid #0CA7DB;
    margin: 1.5em 0;
    padding-left: 1em;
    color: var(--muted, #555);
    font-style: italic;
  }

  .post_content img {
    max-width: 100%;
    height: auto;
    border-radius: 4px;
  }

  @media (max-width: 768px) {
    .container {
      padding: 0 1rem 3rem;
    }

    h1.title {
      font-size: 1.75rem;
    }

    .post_content {
      width: 100%;
      font-size: 1.05rem;
    }
  }
</style>
