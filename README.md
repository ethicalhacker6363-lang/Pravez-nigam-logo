<!doctype html>

<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Pravez Nigam — Logo Page</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#94a3b8;--accent:#06b6d4}
    *{box-sizing:border-box;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial}
    body{margin:0;min-height:100vh;background:linear-gradient(180deg,#071028 0%, #0b1220 100%);color:#e6eef6;display:flex;align-items:center;justify-content:center;padding:32px}
    .wrap{width:100%;max-width:900px}
    header{display:flex;align-items:center;gap:16px;margin-bottom:18px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo-badge{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700;color:#042029}
    h1{margin:0;font-size:20px}
    p.lead{margin:4px 0 0;color:var(--muted)}
    .card{background:rgba(255,255,255,0.03);padding:20px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    .grid{display:grid;grid-template-columns:300px 1fr;gap:20px;align-items:start}
    .preview{display:flex;flex-direction:column;gap:12px;align-items:center}
    .avatar{width:260px;height:260px;border-radius:18px;background:linear-gradient(180deg,#112033,#0b1522);display:flex;align-items:center;justify-content:center;overflow:hidden;border:2px solid rgba(255,255,255,0.04)}
    .avatar img{max-width:100%;max-height:100%;object-fit:cover}
    .placeholder{font-size:48px;color:var(--muted);text-align:center}
    .controls{display:flex;gap:8px;flex-wrap:wrap}
    input[type=file]{display:none}
    .btn{background:linear-gradient(90deg,var(--accent),#7c3aed);padding:10px 14px;border-radius:10px;color:#042029;font-weight:600;border:none;cursor:pointer}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}
    .instructions{color:var(--muted);line-height:1.5}
    .meta{margin-top:12px;color:var(--muted);font-size:13px}
    footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
    @media (max-width:760px){.grid{grid-template-columns:1fr;}.avatar{width:200px;height:200px}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo-badge">PN</div>
        <div>
          <h1>Created by Pravez Nigam</h1>
          <p class="lead">Logo / Photo preview aur download page</p>
        </div>
      </div>
    </header><div class="card">
  <div class="grid">
    <div class="preview">
      <div class="avatar" id="avatar">
        <!-- default placeholder -->
        <div class="placeholder" id="placeholder">PN</div>
      </div>

      <div class="controls">
        <label class="btn" for="fileInput">Upload Photo</label>
        <input type="file" id="fileInput" accept="image/*">
        <button class="btn ghost" id="removeBtn">Remove</button>
        <a id="downloadBtn" class="btn ghost" download="pravez-logo.png" style="display:none;">Download</a>
      </div>

      <div class="meta">PNG/JPG support — square images recommended for logos</div>
    </div>

    <div>
      <h3>Instructions (Hindi)</h3>
      <p class="instructions">Aap "Upload Photo" par click karke apna logo ya photo upload kar sakte hain. Upload karne par aapko turant preview dikhega. "Download" se aap previewed image ko apne device par save kar sakte hain. "Remove" se placeholder wapas aa jayega.</p>

      <h3 style="margin-top:12px">Customization</h3>
      <p class="instructions">Agar aap chahen to main is page mein company name, background color, ya automatic server upload (backend) add kar sakta hoon. Bas bataiye kya change chahiye.</p>

      <div style="margin-top:14px;">
        <strong>Note:</strong>
        <p class="instructions">Ye page purely client-side hai — iska matlab koi photo server par nahi jata jab tak aap server code na add karein.</p>
      </div>
    </div>
  </div>

  <footer>© <strong>Pravez Nigam</strong> — Created by Pravez Nigam</footer>
</div>

  </div>  <script>
    const fileInput = document.getElementById('fileInput');
    const avatar = document.getElementById('avatar');
    const placeholder = document.getElementById('placeholder');
    const removeBtn = document.getElementById('removeBtn');
    const downloadBtn = document.getElementById('downloadBtn');

    function showImage(file){
      const reader = new FileReader();
      reader.onload = e => {
        placeholder.style.display = 'none';
        avatar.innerHTML = '';
        const img = document.createElement('img');
        img.src = e.target.result;
        avatar.appendChild(img);

        // prepare download link
        downloadBtn.style.display = 'inline-block';
        downloadBtn.href = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    fileInput.addEventListener('change', (ev) => {
      const f = ev.target.files && ev.target.files[0];
      if(!f) return;
      showImage(f);
    });

    removeBtn.addEventListener('click', ()=>{
      avatar.innerHTML = '';
      placeholder.style.display = 'block';
      avatar.appendChild(placeholder);
      fileInput.value = '';
      downloadBtn.style.display = 'none';
    });

    // drag & drop support
    ['dragenter','dragover'].forEach(evt => {
      avatar.addEventListener(evt, (e)=>{ e.preventDefault(); e.stopPropagation(); avatar.style.outline = '3px solid rgba(6,182,212,0.12)'; });
    });
    ['dragleave','drop'].forEach(evt => {
      avatar.addEventListener(evt, (e)=>{ e.preventDefault(); e.stopPropagation(); avatar.style.outline = 'none'; });
    });
    avatar.addEventListener('drop', (e)=>{
      const dt = e.dataTransfer;
      if(dt && dt.files && dt.files[0]) showImage(dt.files[0]);
    });
  </script></body>
</html>
