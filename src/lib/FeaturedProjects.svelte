<script>
  import { base } from "$app/paths";
  import projects from "$lib/featured.json";
</script>

<section class="featured" id="projects">
  <h3>Selected projects</h3>
  <ul>
    {#each projects as project}
      <li>
        <h4><a href="{base}{project.href}">{project.title}</a></h4>
        <p>{project.description}</p>
        <p class="tags">{project.tags.join(" · ")}</p>
      </li>
    {/each}
  </ul>
  <p><a href="{base}/portfolio">See the full portfolio</a></p>
</section>

<style>
  .featured {
    color: #111;
  }

  ul {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 24rem), 1fr));
    gap: 1.5rem 2rem;
    list-style: none;
    margin: 1.5rem 0;
    padding: 0;
  }

  h4 {
    font-size: 1.1em;
    margin: 0 0 0.4rem;
  }

  p {
    font-size: 0.95em;
    line-height: 1.5;
    margin: 0 0 0.4rem;
  }

  .tags {
    color: #555;
    font-size: 0.8em;
  }

  a {
    color: #0b6f91;
  }
</style>
