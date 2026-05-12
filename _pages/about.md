---
permalink: /
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
  .home-hero {
    padding: 2.5rem 0 1.25rem;
  }

  .home-kicker {
    margin: 0 0 0.7rem;
    color: #247166;
    font-size: 0.78rem;
    font-weight: 800;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  .home-title {
    margin: 0;
    color: #17211b;
    font-size: clamp(2.25rem, 7vw, 4.4rem);
    line-height: 0.98;
    letter-spacing: 0;
  }

  .home-lead {
    max-width: 780px;
    margin: 1.25rem 0 0;
    color: #5f6d64;
    font-size: 1.12rem;
    line-height: 1.75;
  }

  .home-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1.5rem;
  }

  .home-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 42px;
    padding: 0 1rem;
    border: 1px solid #247166;
    border-radius: 8px;
    color: #18524b !important;
    font-weight: 800;
    text-decoration: none !important;
  }

  .home-button.primary {
    color: #ffffff !important;
    background: #247166;
  }

  .home-section {
    margin-top: 2.6rem;
  }

  .home-section h2 {
    margin-bottom: 1rem;
    color: #17211b;
    font-size: 1.7rem;
    letter-spacing: 0;
  }

  .project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 1rem;
  }

  .project-card {
    display: block;
    min-height: 190px;
    padding: 1.1rem;
    border: 1px solid #d9ddd6;
    border-radius: 8px;
    background: #ffffff;
    color: #17211b !important;
    text-decoration: none !important;
    box-shadow: 0 10px 24px rgba(23, 33, 27, 0.06);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .project-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 14px 32px rgba(23, 33, 27, 0.1);
  }

  .project-card small {
    color: #bf7540;
    font-weight: 850;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .project-card h3 {
    margin: 0.9rem 0 0.45rem;
    color: #17211b;
    font-size: 1.08rem;
    line-height: 1.28;
  }

  .project-card p {
    margin: 0;
    color: #5f6d64;
    line-height: 1.6;
  }

  .focus-list {
    display: grid;
    gap: 0.75rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .focus-list li {
    padding: 0.85rem 1rem;
    border-left: 4px solid #247166;
    border-radius: 0 8px 8px 0;
    background: #f7f4ef;
    color: #48564d;
  }
</style>

<section class="home-hero">
  <p class="home-kicker">Machine learning | Computer vision | AI experiments</p>
  <h1 class="home-title">Hi, I am Yunhe Zheng.</h1>
  <p class="home-lead">
    I build and study machine learning systems, with interests in computer vision,
    adversarial robustness, and generative modeling. This site collects my projects,
    experiments, and notes as they grow.
  </p>
  <div class="home-actions">
    <a class="home-button primary" href="#projects">View projects</a>
    <a class="home-button" href="https://github.com/YunheZheng">GitHub profile</a>
  </div>
</section>

<section class="home-section" id="projects">
  <h2>Selected Projects</h2>
  <div class="project-grid">
    <a class="project-card" href="https://github.com/YunheZheng/ResNet-FGSM-CIFAR10-Adversarial">
      <small>Adversarial ML</small>
      <h3>ResNet FGSM CIFAR-10 Adversarial</h3>
      <p>Experiments around model behavior under fast gradient sign perturbations and robustness evaluation.</p>
    </a>

    <a class="project-card" href="https://github.com/YunheZheng/handwritten-digit-generation">
      <small>Generative Models</small>
      <h3>Handwritten Digit Generation</h3>
      <p>Practice with neural generation workflows for handwritten digit images and model training.</p>
    </a>

    <a class="project-card" href="https://github.com/YunheZheng/cv-practice">
      <small>Computer Vision</small>
      <h3>CV Practice</h3>
      <p>A collection of computer vision exercises, implementation notes, and project experiments.</p>
    </a>
  </div>
</section>

<section class="home-section">
  <h2>Focus</h2>
  <ul class="focus-list">
    <li>Building reproducible experiments that make model behavior easier to inspect.</li>
    <li>Learning from computer vision projects, benchmarks, and practical implementations.</li>
    <li>Turning research ideas into clear project pages and code that can be revisited.</li>
  </ul>
</section>
