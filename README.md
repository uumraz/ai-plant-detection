<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Plant Disease AI — Leaf Diagnostics</title>
  <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
  <div class="page-shell">
    <header class="topbar">
      <div class="brand">
        <span class="brand-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/>
            <path d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"/>
          </svg>
        </span>
        <div>
          <h1>Plant Disease AI</h1>
          <p class="subtitle">Leaf health screening &amp; MobileNetV2 diagnostics</p>
        </div>
      </div>

      <div class="status-pill {{ 'status-active' if model_active else 'status-demo' }}">
        <span class="status-dot"></span>
        {% if model_active %}
          PyTorch MobileNetV2 ({{ model_classes|length }} classes{% if model_val_acc is not none %}, {{ model_val_acc }}% val acc{% endif %})
        {% else %}
          Demo Heuristic Mode (Untrained)
        {% endif %}
      </div>
    </header>

    {% if not model_active %}
    <div class="info-banner">
      <strong>Demo Heuristic Analyzer Active:</strong> No <code>plant_disease_model.pth</code> checkpoint was found yet, so predictions use leaf color &amp; lesion heuristics. Run <code>python train.py --data-dir &lt;dataset&gt;</code> (or <code>--demo-synthetic</code>) to activate trained PyTorch inference.
    </div>
    {% endif %}

    {% if error %}
    <div class="alert-error" role="alert">
      <strong>Upload Error:</strong> {{ error }}
    </div>
    {% endif %}

    <main class="main-grid {{ 'has-result' if prediction else '' }}">
      <section class="card upload-card">
        <h2>Upload Leaf Image</h2>
        <p class="muted">Select or drag a clear, close-up photo of a plant leaf (PNG, JPG, WEBP, BMP).</p>

        <form action="{{ url_for('index') }}" method="POST" enctype="multipart/form-data" id="upload-form">
          <label for="image-input" class="dropzone" id="dropzone">
            <input
              type="file"
              id="image-input"
              name="image"
              accept=".png,.jpg,.jpeg,.webp,.bmp,image/*"
              required
            >
            <div class="dropzone-placeholder" id="dropzone-placeholder">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" class="upload-svg">
                <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
                <polyline points="17 8 12 3 7 8"/>
                <line x1="12" y1="3" x2="12" y2="15"/>
              </svg>
              <span class="drop-title">Drop a leaf image here or click to browse</span>
              <span class="drop-hint">Max size 16 MB</span>
            </div>
            <img id="preview-img" class="preview-img hidden" alt="Selected leaf preview">
          </label>

          <div class="file-meta hidden" id="file-meta">
            <span id="file-name"></span>
          </div>

          <div class="form-actions">
            <button type="submit" class="btn-primary" id="submit-btn">Analyze Leaf</button>
            {% if prediction %}
            <a href="{{ url_for('index') }}" class="btn-secondary">Reset</a>
            {% endif %}
          </div>
        </form>
      </section>

      {% if prediction %}
      <section class="card result-card">
        <div class="result-header">
          <div>
            <span class="mode-tag">{{ prediction.mode_label }}</span>
            <h2>{{ prediction.details.display_name }}</h2>
          </div>
          {% set sev = prediction.details.severity|lower %}
          <span class="severity-badge {{ 'sev-healthy' if sev == 'healthy' else ('sev-high' if sev == 'high' else 'sev-moderate') }}">
            {{ prediction.details.severity }}
          </span>
        </div>

        {% if prediction.warning %}
        <div class="alert-warning">{{ prediction.warning }}</div>
        {% endif %}

        <div class="result-overview">
          {% if image_url %}
          <div class="analyzed-thumb">
            <img src="{{ image_url }}" alt="Analyzed leaf image">
          </div>
          {% endif %}
          <div class="overview-body">
            <div class="confidence-row">
              <span>Confidence</span>
              <strong>{{ prediction.confidence }}%</strong>
            </div>
            <div class="progress-track">
              <div class="progress-fill" style="width: {{ prediction.confidence }}%;"></div>
            </div>
            <p class="summary-text">{{ prediction.details.summary }}</p>
          </div>
        </div>

        <div class="section-block">
          <h3>Top Predictions</h3>
          <ul class="top-list">
            {% for item in prediction.top_predictions %}
            <li>
              <div class="top-label-row">
                <span>{{ item.display_name }}</span>
                <strong>{{ item.confidence }}%</strong>
              </div>
              <div class="mini-track">
                <div class="mini-fill" style="width: {{ item.confidence }}%;"></div>
              </div>
            </li>
            {% endfor %}
          </ul>
        </div>

        {% if prediction.leaf_metrics %}
        <div class="section-block">
          <h3>Visual Leaf Health Breakdown</h3>
          <div class="metrics-grid">
            <div class="metric-box">
              <span class="metric-label">Foliage Area</span>
              <strong class="metric-val">{{ prediction.leaf_metrics.leaf_coverage_pct }}%</strong>
            </div>
            <div class="metric-box">
              <span class="metric-label">Healthy Green</span>
              <strong class="metric-val">{{ prediction.leaf_metrics.healthy_green_pct }}%</strong>
            </div>
            <div class="metric-box">
              <span class="metric-label">Yellowing</span>
              <strong class="metric-val">{{ prediction.leaf_metrics.chlorosis_yellow_pct }}%</strong>
            </div>
            <div class="metric-box">
              <span class="metric-label">Dark Lesions</span>
              <strong class="metric-val">{{ prediction.leaf_metrics.necrotic_spots_pct }}%</strong>
            </div>
          </div>
        </div>
        {% endif %}

        <div class="section-block">
          <h3>Recommended Care</h3>
          <ul class="care-list">
            {% for tip in prediction.details.recommendations %}
            <li>{{ tip }}</li>
            {% endfor %}
          </ul>
        </div>
      </section>
      {% endif %}
    </main>
  </div>

  <script>
    (function () {
      const input = document.getElementById("image-input");
      const dropzone = document.getElementById("dropzone");
      const placeholder = document.getElementById("dropzone-placeholder");
      const preview = document.getElementById("preview-img");
      const fileMeta = document.getElementById("file-meta");
      const fileNameEl = document.getElementById("file-name");
      const form = document.getElementById("upload-form");
      const submitBtn = document.getElementById("submit-btn");

      function showPreview(file) {
        if (!file || !file.type.startsWith("image/")) return;
        const reader = new FileReader();
        reader.onload = function (e) {
          preview.src = e.target.result;
          preview.classList.remove("hidden");
          placeholder.classList.add("hidden");
          fileNameEl.textContent = file.name + " (" + Math.round(file.size / 1024) + " KB)";
          fileMeta.classList.remove("hidden");
        };
        reader.readAsDataURL(file);
      }

      input.addEventListener("change", function () {
        if (input.files && input.files[0]) {
          showPreview(input.files[0]);
        }
      });

      ["dragenter", "dragover"].forEach(function (evt) {
        dropzone.addEventListener(evt, function (e) {
          e.preventDefault();
          dropzone.classList.add("dragover");
        });
      });

      ["dragleave", "drop"].forEach(function (evt) {
        dropzone.addEventListener(evt, function (e) {
          e.preventDefault();
          dropzone.classList.remove("dragover");
        });
      });

      dropzone.addEventListener("drop", function (e) {
        const files = e.dataTransfer && e.dataTransfer.files;
        if (files && files[0]) {
          input.files = files;
          showPreview(files[0]);
        }
      });

      form.addEventListener("submit", function () {
        submitBtn.disabled = true;
        submitBtn.textContent = "Analyzing...";
      });
    })();
  </script>
</body>
</html>
git push -u origin main
