<script>
  import { base } from "$app/paths";
  let showMenu = false;
</script>

<div class="nav">
  <nav>
    <h1><a href="/"> Ashvala Vinay </a></h1>
    <ul>
      <li><a href="/blog"> Blog </a></li>
      <li><a href="/cv"> CV </a></li>
      <li><a href="/#publications"> Publications </a></li>
    </ul>
  </nav>
</div>

<style>
  a {
    text-decoration: none;
    color: var(--ink-soft, #222);
    align-self: center;
  }

  a:hover {
    color: #0ca7db;
  }

  h1 {
    width: 50%;
    margin: 0;
  }

  nav {
    display: flex;
    height: auto;
    min-height: 64px;
    margin-top: 10px;
    margin-bottom: 20px;
    flex-direction: row;
    width: 100%;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--rule, #afafaf);
    flex-wrap: wrap;
  }

  ul {
    display: inline-flex;
    justify-content: center;
    margin: 0;
    padding: 0;
  }

  li {
    display: inline-flex;
    padding: 0 1.5em;
    align-content: center;
    justify-content: center;
    font-weight: bold;
  }

  li:last-child {
    padding-right: 0;
  }

  @media (max-width: 768px) {
    nav {
      flex-direction: column;
      gap: 0.5em;
      padding-bottom: 1em;
    }

    h1 {
      width: 100%;
      text-align: center;
    }

    ul {
      width: 100%;
      flex-wrap: wrap;
      gap: 0.5em;
    }

    li {
      padding: 0.5em 1em;
    }

    li:last-child {
      padding-right: 1em;
    }
  }
</style>
