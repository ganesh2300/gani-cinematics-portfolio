# gani-cinematics-portfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gani_cinematics — Works</title>
  <style>
    :root {
      --bg: #1d261f;
      --surface: #253027;
      --text: #f4f6f4;
      --muted: #b7c2b8;
      --border: rgba(244, 246, 244, 0.14);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 20px 64px;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    }
    header {
      max-width: 1120px;
      margin: 0 auto 36px;
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-bottom: 1px solid var(--border);
      padding-bottom: 16px;
    }
    h1 {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 500;
      letter-spacing: 0.04em;
      text-transform: lowercase;
    }
    .subtitle {
      color: var(--muted);
      font-size: 0.85rem;
      text-transform: lowercase;
    }
    main { max-width: 1120px; margin: 0 auto; }
    .project { margin-bottom: 44px; }
    .project-title {
      margin: 0 0 14px;
      font-size: 0.95rem;
      font-weight: 500;
      color: var(--muted);
      text-transform: lowercase;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 12px;
    }
    .grid img {
      width: 100%;
      aspect-ratio: 4 / 5;
      object-fit: cover;
      display: block;
      background: var(--surface);
      border: 1px solid var(--border);
    }
  </style>
</head>
<body>
  <header>
    <h1>gani_cinematics</h1>
    <span class="subtitle">selected works</span>
  </header>
  <main id="works"></main>

  <script>
    const projects = [
      { folder: "aadya", label: "aadya", count: 10 },
      { folder: "event", label: "event", count: 10 },
      { folder: "hamzza", label: "hamzza", count: 10 },
      { folder: "hrishika", label: "hrishika", count: 10 },
      { folder: "madhu", label: "madhu", count: 10 },
      { folder: "ragini", label: "ragini", count: 10 },
      { folder: "revanth", label: "revanth", count: 10 },
      { folder: "wedding-candid", label: "wedding candid", count: 10 },
      { folder: "wedding-candid-2", label: "wedding candid ii", count: 10 }
    ];

    const container = document.getElementById("works");

    projects.forEach(({ folder, label, count }) => {
      const section = document.createElement("section");
      section.className = "project";

      const heading = document.createElement("h2");
      heading.className = "project-title";
      heading.textContent = label;
      section.appendChild(heading);

      const grid = document.createElement("div");
      grid.className = "grid";

      for (let i = 1; i <= count; i++) {
        const img = document.createElement("img");
        img.src = `images/${folder}/${i}.jpg`;
        img.alt = `${label} ${i}`;
        img.loading = "lazy";
        img.onerror = () => img.remove();
        grid.appendChild(img);
      }

      section.appendChild(grid);
      container.appendChild(section);
    });
  </script>
</body>
</html>



