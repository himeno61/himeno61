

<main class="portfolio">
  <h1 class="portfolio-intro">Hi, I'm Łukasz</h1>



  <div class="portfolio-bottom">
    <section class="portfolio-section portfolio-contact">
      <h2>Contact</h2>
      <p>
        You can reach me at <a href="mailto:your@email.com">your@email.com</a>
      </p>
    </section>
    <footer class="portfolio-footer">
      <span>&copy; 2025 Łukasz Binkiewicz</span>
    </footer>
  </div>
</main>

<style>
  .portfolio {
    min-height: 100vh;
    min-height: 100dvh;
    width: 100vw;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    align-items: center;
    background: var(--background, #fff);
  }
  .portfolio-section {
    width: 100%;
    max-width: 600px;
    margin-bottom: 2.5rem;
    text-align: left;
  }
  .portfolio-section h2 {
    font-size: 1.3rem;
    margin-bottom: 0.7rem;
    color: #646cff;
  }
  .portfolio-bottom {
    width: 100%;
    margin-top: auto;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .portfolio-contact {
    margin-bottom: 0;
  }
  .portfolio-footer {
    font-size: 0.95rem;
    color: #888;
    margin-bottom: 1rem;
    text-align: center;
    width: 100%;
  }
  @media (max-width: 600px) {
    .portfolio {
      padding: 0 0.5rem;
    }
    .portfolio-section {
      max-width: 98vw;
    }
    .portfolio-intro {
      max-width: 98vw;
    }
  }
</style>
