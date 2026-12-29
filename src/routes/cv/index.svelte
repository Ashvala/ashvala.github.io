<script>
  import Page from './page.md';
  import { base } from "$app/paths";

  function goBack() {
    window.location.href = "/";
  }
</script>

<svelte:head>
  <link rel="stylesheet" href="https://maxst.icons8.com/vue-static/landings/line-awesome/line-awesome/1.3.0/css/line-awesome.min.css">
  <title>CV - Ashvala Vinay</title>
</svelte:head>

<main>
  <div class="backButton" on:click={goBack}>
    <i class="las la-angle-left"></i>
  </div>
  <article class="cv-page">
    <Page />
  </article>
</main>

<style>
  main {
    min-height: 100vh;
    background: var(--cv-desk, #f8f9fa);
  }

  .cv-page {
    max-width: 900px;
    margin: 0 auto;
    padding: 2rem 2rem 4rem;
    background: var(--cv-sheet, #fff);
    min-height: 100vh;
  }

  .backButton {
    position: fixed;
    top: 1rem;
    left: 1rem;
    width: 40px;
    height: 40px;
    color: var(--ink-soft, #333);
    background: var(--frame, #fff);
    border-radius: 50%;
    cursor: pointer;
    z-index: 100;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    transition: all 0.2s ease;
  }

  .backButton i {
    font-size: 1.2em;
  }

  .backButton:hover {
    background: #333;
    color: #fff;
    transform: scale(1.05);
  }

  @media (max-width: 768px) {
    .cv-page {
      padding: 1.5rem 1rem 3rem;
    }

    .backButton {
      top: 0.5rem;
      left: 0.5rem;
      width: 36px;
      height: 36px;
    }
  }

  /* Print styles - A4 format */
  @media print {
    main {
      background: #fff;
    }

    .cv-page {
      max-width: none;
      width: 210mm;
      min-height: 297mm;
      padding: 10mm 15mm;
      margin: 0;
      box-shadow: none;
    }

    .backButton {
      display: none;
    }
  }
</style>
