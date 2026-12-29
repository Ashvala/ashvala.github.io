<!-- <svelte:head> 
  <script src="//mozilla.github.io/pdf.js/build/pdf.mjs" type="module"></script>
</svelte:head> -->
<script>
    export const ssr = false;

    import { base } from "$app/paths";
    import Nav from "$lib/Nav.svelte";
    import Footer from "$lib/Footer.svelte";
    import Pdf from "../../lib/pdf.svelte";
    import publications from "./publications.json";
</script>


<div class="mainContainer">
  <div class="container">
    <Nav />
    <h2>Publications</h2>
    <div class="row">
      <div class="col">
        <div class="content">
          {#each publications.publications as publication}
          <div class="pdf_container">
            <Pdf url="{base}/pdfs/{publication.url}" meta={publication} />
          </div>
          {/each}
        </div>
      </div>
    </div>
    <Footer />
  </div>
</div>


<style>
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

    .mainContainer {
        color: var(--ink-soft, #333);
    }
    h2{
        margin-top: 1em;
        font-weight: 600;
        color: var(--ink-soft, #222);
    }
    .pdf_container {
      display: flex;
      flex-direction: row; 
      justify-content: center;
      align-items: center;
      width: 100%;
      height: 100%;
      margin-bottom: 2em;

    }
    .content{ 
      margin-top: 2em;
    }

    @media only screen and (max-width: 600px) {
      
    }

</style>