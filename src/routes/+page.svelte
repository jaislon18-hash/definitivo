<script>
    import { fade, fly } from 'svelte/transition';
    import { cubicOut } from 'svelte/easing';
  
    const name = "JAISLON";
    const title = "FRONT-END DEVELOPER";
  
    const projects = [
      { number: "01", title: "Enterprise Dashboard", year: "2024" },
      { number: "02", title: "SaaS Platform", year: "2025" }
    ];
  
    const skills = [
      "TypeScript",
      "React",
      "Angular",
      "Node.js",
      "Express",
      "REST APIs",
      "mySQL",
    ];
  </script>
  
  <style>
    :global(body) {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: #000000;
      color: #ffffff;
    }
  
    .container {
      min-height: 90vh;
      padding: 3rem 5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
  
    .top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 4rem;
    }
  
    .left h1 {
      font-size: 5rem;
      margin: 0;
      font-weight: 800;
      letter-spacing: -2px;
    }
  
    .left h2 {
      font-size: 4rem;
      margin: 0;
      color: transparent;
      -webkit-text-stroke: 1px #ffffff;
      font-weight: 800;
    }
  
    .description {
      max-width: 500px;
      color: #aaaaaa;
      margin-top: 2rem;
      line-height: 1.6;
    }
  
    .buttons {
      margin-top: 2rem;
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }
  
    .btn {
      padding: 0.7rem 1.5rem;
      border: 1px solid #fff;
      background: transparent;
      color: #fff;
      cursor: pointer;
      transition: 0.3s;
      text-decoration: none;
      display: inline-block;
    }
  
    .btn:hover {
      background: #fff;
      color: #000;
    }
  
    .right {
      text-align: right;
    }
  
    .section-title {
      font-size: 1rem;
      color: #666;
      margin-bottom: 1rem;
      text-transform: uppercase;
      letter-spacing: 2px;
    }
  
    .project-item {
      margin-bottom: 0.8rem;
      font-size: 0.95rem;
    }
  
    .skills {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
      justify-content: flex-end;
      margin-top: 1rem;
    }
  
    .skill {
      border: 1px solid #222;
      padding: 0.4rem 0.9rem;
      font-size: 0.75rem;
      transition: 0.3s;
    }
  
    .skill:hover {
      background: #111;
    }
  
    .bottom {
      display: flex;
      justify-content: space-between;
      font-size: 0.8rem;
      color: #555;
      margin-top: 3rem;
    }
  
    /* ===== RESPONSIVIDADE ===== */
    @media (max-width: 1024px) {
      .container {
        padding: 2rem 3rem;
      }
  
      .left h1 {
        font-size: 3.5rem;
      }
  
      .left h2 {
        font-size: 3rem;
      }
    }
  
    @media (max-width: 768px) {
      .top {
        flex-direction: column;
        gap: 3rem;
      }
  
      .right {
        text-align: left;
      }
  
      .skills {
        justify-content: flex-start;
      }
  
      .left h1 {
        font-size: 2.8rem;
      }
  
      .left h2 {
        font-size: 2.2rem;
      }
  
      .container {
        padding: 2rem;
      }
  
      .bottom {
        flex-direction: column;
        gap: 0.5rem;
        align-items: flex-start;
      }
    }
  
    @media (max-width: 480px) {
      .left h1 {
        font-size: 2.2rem;
      }
  
      .left h2 {
        font-size: 1.8rem;
      }
  
      .description {
        font-size: 0.9rem;
      }
  
      .btn {
        width: 100%;
        text-align: center;
      }
    }

    
  </style>
  
  <div class="container" in:fade>
    <div class="top">
      <div class="left">
        <h1>{name}</h1>
        <h2>{title}</h2>
  
        <div class="description">
          Desenvolvedor com experiência sólida em TypeScript, React e Angular.
          Especializado em aplicações modernas, performáticas e escaláveis.
        </div>
  
        <div class="buttons">
          <a href="mailto:jaislon18@gmail.com" class="btn">Email</a>
          <a href="https://github.com/dashboard" target="_blank" rel="noopener noreferrer" class="btn">GitHub</a>
          <a href="https://www.linkedin.com/in/jaislon-1-598260394/" target="_blank" rel="noopener noreferrer" class="btn">LinkedIn</a>
        </div>
      </div>
  
      <div class="right">
        <div>
          <div class="section-title">Projects</div>
          {#each projects as project}
            <div class="project-item" in:fly={{ y: 20, duration: 500, easing: cubicOut }}>
              {project.number} — {project.title} ({project.year})
            </div>
          {/each}
        </div>
  
        <div style="margin-top:2rem;">
          <div class="section-title">Skills</div>
          <div class="skills">
            {#each skills as skill}
              <div class="skill">{skill}</div>
            {/each}
          </div>
        </div>
      </div>
    </div>
  
    <div class="bottom">
      <div>© {new Date().getFullYear()} {name}</div>
      <div>Front-End Developer</div>
    </div>
  </div>