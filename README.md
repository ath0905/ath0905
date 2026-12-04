<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Atharva Khambete — Applied AI &amp; Cloud Security Engineer</title>
  <style>
    :root {
      --bg: #0b1120;
      --surface: #111827;
      --surface-alt: #0f172a;
      --border: #1e293b;
      --text: #e2e8f0;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-soft: rgba(56, 189, 248, 0.12);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1rem 4rem;
    }
    .container { max-width: 920px; margin: 0 auto; }
    header {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      margin-bottom: 2rem;
    }
    header h1 { font-size: 2rem; font-weight: 700; color: #f8fafc; }
    .subtitle { color: var(--accent); font-weight: 600; margin-top: 0.35rem; }
    .meta { color: var(--muted); font-size: 0.95rem; margin-top: 0.4rem; }
    .links { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-top: 1.25rem; }
    .links a {
      color: var(--text);
      background: var(--surface-alt);
      border: 1px solid var(--border);
      padding: 0.45rem 0.85rem;
      border-radius: 8px;
      text-decoration: none;
      font-size: 0.9rem;
    }
    .links a:hover { border-color: var(--accent); color: var(--accent); }
    section {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.75rem;
      margin-bottom: 1.75rem;
    }
    h2 {
      font-size: 1.3rem;
      color: #f8fafc;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.6rem;
      margin-bottom: 1.1rem;
    }
    h3 { font-size: 1.05rem; color: #f1f5f9; margin-bottom: 0.25rem; }
    .role-meta { color: var(--muted); font-size: 0.9rem; margin-bottom: 0.6rem; }
    .item { margin-bottom: 1.35rem; }
    .item:last-child { margin-bottom: 0; }
    ul { padding-left: 1.25rem; }
    li { margin-bottom: 0.4rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; }
    .card {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.1rem;
    }
    .badge {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.2rem 0.55rem;
      border-radius: 999px;
      margin-bottom: 0.5rem;
    }
    .card p { font-size: 0.92rem; color: var(--text); margin-bottom: 0.6rem; }
    .card-links a { font-size: 0.85rem; color: var(--accent); text-decoration: none; margin-right: 0.75rem; }
    .card-links a:hover { text-decoration: underline; }
    .skill-row { margin-bottom: 0.65rem; font-size: 0.95rem; }
    .skill-label { font-weight: 600; color: #f8fafc; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Atharva Khambete</h1>
      <div class="subtitle">Applied AI &amp; Cloud Security Engineer</div>
      <div class="meta">Pune, India &bull; B.E. IT @ MMCOE, SPPU (CGPA: 9.5/10, Expected June 2027)</div>
      <div class="links">
        <a href="mailto:atharvakhambete1@gmail.com">atharvakhambete1@gmail.com</a>
        <a href="tel:+917378630025">+91-7378630025</a>
        <a href="https://www.linkedin.com/in/atharva-khambete-a8326628a" target="_blank" rel="noopener">LinkedIn</a>
        <a href="https://github.com/ath0905" target="_blank" rel="noopener">GitHub</a>
      </div>
    </header>

    <section id="summary">
      <h2>Professional Summary</h2>
      <p>
        Applied AI and Cloud Engineer specializing in secure ML pipelines, Edge AI deployment, MLOps, and real-time anomaly detection. Experienced in translating ML research into production inference infrastructure on AWS and Kubernetes with security-by-design (TLS 1.3, mTLS, X.509 PKI, AES-256-GCM, least-privilege IAM). Published researcher (IEEE, IJIRT), patent holder (Appl. No. 202521103141), and open-source Python author with 6,450+ PyPI downloads across <code>nato-opt</code>, <code>secure-torch</code>, and <code>leaklint</code>.
      </p>
    </section>

    <section id="experience">
      <h2>Experience</h2>
      <div class="item">
        <h3>Qutrit Innovations Pvt. Ltd. — Cloud and Security Intern</h3>
        <div class="role-meta">Feb 2026 – Present &bull; Pune, India</div>
        <ul>
          <li>Engineered the SchemaMatrix Delta Engine (SMDE) with a stateless, baseline-default architecture, eliminating computational overhead and data-corruption risk from dropped packets in traditional stateful delta encoding.</li>
          <li>Implemented end-to-end IoT sensor telemetry encryption using AES-256-GCM at rest and TLS 1.3 with X.509 mutual authentication (mTLS) in transit.</li>
          <li>Deployed lightweight Edge AI models for real-time anomaly detection on streaming sensor data with edge-side preprocessing to reduce cloud transmission overhead.</li>
        </ul>
      </div>
      <div class="item">
        <h3>Qutrit Innovations Pvt. Ltd. — Research Intern</h3>
        <div class="role-meta">Aug 2025 – Oct 2025 &bull; Pune, India</div>
        <ul>
          <li>Architected edge-to-cloud IoT infrastructure on AWS using security-by-design: least-privilege IAM, network segmentation, and encrypted transport.</li>
          <li>Reduced non-production AWS compute spend by 50% through EC2 Spot Instances, lifecycle-policy tuning, and resource-utilization monitoring.</li>
        </ul>
      </div>
    </section>

    <section id="projects">
      <h2>Projects &amp; Publications</h2>
      <div class="grid">
        <article class="card">
          <span class="badge">2nd Place &bull; Ensylon AIOps Challenge 2026</span>
          <h3>AIOps Correlation &amp; Triage Pipeline</h3>
          <p>Hexagonal pipeline (Python, FastAPI) ingesting AWS CloudWatch, application logs, and Grafana alerts; redacts PII, correlates incidents via structural evidence, scores severity and confidence separately, gates Claude-drafted tickets via human-in-the-loop review, and exposes data over a read-only MCP server. Validated with 392 fixture-driven tests.</p>
          <div class="card-links">
            <a href="https://github.com/ath0905" target="_blank" rel="noopener">GitHub</a>
          </div>
        </article>

        <article class="card">
          <span class="badge">Patent Published (Appl. No. 202521103141)</span>
          <h3>NATO: Novel Adaptive Training Optimizer</h3>
          <p>PyTorch optimizer guiding training toward flat, noise-resilient minima for strong generalization, calibration, and adversarial robustness without Sharpness-Aware Minimization (SAM) overhead. Statistically significant gains (p &lt; 0.001) on CIFAR-10, CIFAR-100, SVHN, and DESI; 3,250+ PyPI downloads.</p>
          <div class="card-links">
            <a href="https://pypi.org/project/nato-opt/" target="_blank" rel="noopener">PyPI (nato-opt)</a>
            <a href="https://pepy.tech/project/nato-opt" target="_blank" rel="noopener">Downloads</a>
          </div>
        </article>

        <article class="card">
          <span class="badge">IEEE Cloud Summit 2026</span>
          <h3>Security Feedback Control Architecture (SFCA)</h3>
          <p>Three-layer Model Predictive Control (MPC) framework enforcing Input-to-State Stability (ISS) in enterprise cloud infrastructure to prevent cascading failures from sequential defensive actions. Achieved a 9–10x reduction in system violations versus baselines.</p>
          <div class="card-links">
            <a href="https://ath0905.github.io/SFCA_Demo/" target="_blank" rel="noopener">Live Demo</a>
          </div>
        </article>

        <article class="card">
          <span class="badge">IJIRT Publication 2025</span>
          <h3>Secure-Torch: AI Runtime Trust Gateway</h3>
          <p>Defense-in-depth trust gateway and Python library preventing arbitrary code execution during unsafe AI model deserialization (such as pickle checkpoints). 2,300+ PyPI downloads.</p>
          <div class="card-links">
            <a href="https://pypi.org/project/secure-torch/" target="_blank" rel="noopener">PyPI (secure-torch)</a>
            <a href="https://pepy.tech/project/secure-torch" target="_blank" rel="noopener">Downloads</a>
          </div>
        </article>

        <article class="card">
          <span class="badge">Open-Source Python Library</span>
          <h3>LeakLint: ML Data Leakage Detection</h3>
          <p>Framework-agnostic library detecting train/test overlap, temporal and group leakage, target proxies, and preprocessing leakage before training, with GitHub Actions CI/CD integration and SARIF output for PR gates. 900+ PyPI downloads.</p>
          <div class="card-links">
            <a href="https://pypi.org/project/leaklint/" target="_blank" rel="noopener">PyPI (leaklint)</a>
          </div>
        </article>
      </div>
    </section>

    <section id="skills">
      <h2>Technical Skills</h2>
      <div class="skill-row"><span class="skill-label">Languages:</span> Python, C++, C, Rust, Bash, SQL</div>
      <div class="skill-row"><span class="skill-label">ML &amp; AI:</span> PyTorch, TensorFlow, Scikit-learn, Deep Learning, Reinforcement Learning, Anomaly Detection, Edge AI, LLM Integration, MLOps</div>
      <div class="skill-row"><span class="skill-label">Cloud &amp; DevOps:</span> AWS (EC2, IAM, CloudWatch), Docker, Kubernetes, Terraform, CI/CD, GitHub Actions, Linux, Git</div>
      <div class="skill-row"><span class="skill-label">Security:</span> TLS 1.3, mTLS, X.509 PKI, AES-256-GCM, IAM, Network Segmentation, Model Runtime Security, SARIF</div>
      <div class="skill-row"><span class="skill-label">Systems &amp; Tools:</span> FastAPI, MCP, eBPF, MQTT, IoT, Grafana, OMNeT++</div>
    </section>

    <section id="achievements">
      <h2>Publications, Patents &amp; Achievements</h2>
      <ul>
        <li><strong>IEEE Cloud Summit 2026 (Washington, DC):</strong> Security Feedback Control Architecture (SFCA).</li>
        <li><strong>IJIRT (2025):</strong> Secure-Torch: Trust Gateway for AI Runtime Security.</li>
        <li><strong>Patent Published (2025):</strong> NATO: Novel Adaptive Training Optimizer (Appl. No. 202521103141).</li>
        <li><strong>2nd Place:</strong> Ensylon AIOps Challenge 2026 (Team Mavericks).</li>
        <li><strong>Open Source:</strong> 6,450+ total PyPI downloads across <code>nato-opt</code>, <code>secure-torch</code>, and <code>leaklint</code>.</li>
      </ul>
    </section>
  </div>
</body>
</html>
```[cite: 1, 2]
