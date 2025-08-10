<!--
  InvitacionBoda.html
  - Archivo listo para usar: copia en tu equipo y ábrelo en el navegador.
  - Instrucciones rápidas:
      1) Reemplaza los textos entre << >> (nombres, fecha, lugar, mapa, etc.).
      2) Para usar Google Forms como RSVP: busca "YOUR_GOOGLE_FORM_EMBED_URL" y reemplázalo por la URL de tu formulario.
      3) Si quieres recopilar respuestas sin herramientas externas, el formulario interno guarda respuestas en memoria del navegador y permite descargar un CSV.
      4) Para publicar en internet: súbelo a Netlify, Vercel o GitHub Pages.
-->

<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Invitación de Boda — <<Nombre1 & Nombre2>></title>
  <meta name="description" content="Invitación de boda de <<Nombre1 y Nombre2>> — confirma asistencia aquí">
  <style>
    :root{
      --bg:#f7f6f3; --card:#ffffff; --accent:#b9846f; --muted:#666;
      --max-width:900px;
      --radius:14px;
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:linear-gradient(180deg,var(--bg),#fff);color:#222}
    .container{max-width:var(--max-width);margin:28px auto;padding:24px}
    header{display:flex;gap:20px;align-items:center}
    .hero{background:var(--card);border-radius:var(--radius);padding:28px;display:flex;flex-direction:column;align-items:center;box-shadow:0 6px 18px rgba(20,20,20,0.06)}
    .names{font-family: 'Georgia', serif;font-size:28px;margin:8px 0}
    .date{color:var(--muted);margin-bottom:12px}
    .cover-img{width:100%;height:260px;border-radius:10px;object-fit:cover;display:block}

    .grid{display:grid;grid-template-columns:1fr 360px;gap:20px;margin-top:20px}
    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 14px rgba(20,20,20,0.04)}

    .section h3{margin:0 0 10px 0}
    p{color:#333;line-height:1.5}

    .map{width:100%;height:220px;border-radius:8px;object-fit:cover;border:0}

    form .row{display:flex;gap:10px;margin-bottom:10px}
    input[type=text], input[type=email], select, textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e6e6}
    .btn{display:inline-block;padding:10px 16px;border-radius:10px;background:var(--accent);color:white;border:0;cursor:pointer}
    .btn.secondary{background:#7f8c8d}

    .rsvp-list{max-height:220px;overflow:auto;margin-top:10px;padding:6px;border-radius:8px;border:1px dashed #eee}

    footer{text-align:center;color:var(--muted);margin-top:24px;font-size:14px}

    @media (max-width:880px){
      .grid{grid-template-columns:1fr;}
      .names{font-size:22px}
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="hero">
      <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?q=80&w=1400&auto=format&fit=crop&ixlib=rb-4.0.3&s=6a0d4b2f0c3e6a5a1d1f9f0c6b1e0f3d" alt="Portada" class="cover-img">
      <div class="names"><<Nombre1 &amp; Nombre2>></div>
      <div class="date"><<Sábado, 14 de Junio de 2026 · 17:00>></div>
      <div style="text-align:center;max-width:720px;color:var(--muted)">Nos casamos y nos encantaría que compartieras este día con nosotros. Aquí tienes la información del evento y un formulario para confirmar asistencia.</div>
    </div>

    <div class="grid">
      <main>
        <section class="card section">
          <h3>Detalles</h3>
          <p><strong>Lugar:</strong> &lt;&lt;Iglesia San Pedro / Finca La Alameda&gt;&gt; — Dirección: <<Calle Ejemplo 123, Ciudad>></p>
          <p><strong>Horario:</strong> Ceremonia 17:00 · Cóctel 19:00 · Banquete 20:30</p>
          <p><strong>Etiqueta:</strong> Formal / Cóctel</p>
          <p><a href="https://www.google.com/maps" target="_blank">Ver en Google Maps</a> (sustituye el enlace por la ubicación exacta).</p>
        </section>

        <section class="card section" style="margin-top:16px">
          <h3>Galería</h3>
          <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px">
            <img src="https://images.unsplash.com/photo-1524503033411-c9566986fc8f?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=2d1a3f1c3b3a6b7c8d9e" alt="" style="width:100%;height:100px;object-fit:cover;border-radius:8px">
            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=3a2b1c5a6d7e8f9a0b1c" alt="" style="width:100%;height:100px;object-fit:cover;border-radius:8px">
            <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=4c3b2a1f0e9d8c7b6a5f" alt="" style="width:100%;height:100px;object-fit:cover;border-radius:8px">
          </div>
        </section>

        <section class="card section" style="margin-top:16px">
          <h3>Lista de regalo</h3>
          <p>Si queréis, podéis colaborar con nuestra luna de miel o ver la lista <a href="#">aquí</a>. (Reemplaza por tu enlace favorito o cuenta).</p>
        </section>
      </main>

      <aside>
        <div class="card">
          <h3>Confirmar asistencia</h3>

          <!-- Opción A: Embed de Google Form (descomenta y pon tu URL) -->
          <!--
          <iframe src="YOUR_GOOGLE_FORM_EMBED_URL" width="100%" height="600" frameborder="0" marginheight="0" marginwidth="0">Cargando…</iframe>
          -->

          <!-- Opción B: Formulario integrado (funciona sin backend; las respuestas quedan en el navegador del organizador) -->
          <form id="rsvpForm">
            <div class="row">
              <input type="text" id="name" placeholder="Tu nombre*" required>
            </div>
            <div class="row">
              <select id="attend" required>
                <option value="">¿Asistirás?*</option>
                <option value="Sí">Sí</option>
                <option value="No">No</option>
                <option value="Tal vez">Tal vez</option>
              </select>
            </div>
            <div class="row">
              <input type="text" id="guests" placeholder="Número de acompañantes (0)" pattern="[0-9]*">
            </div>
            <div class="row">
              <select id="meal">
                <option value="">Preferencia de comida (opcional)</option>
                <option value="Carne">Carne</option>
                <option value="Pescado">Pescado</option>
                <option value="Vegetariano">Vegetariano</option>
              </select>
            </div>
            <div class="row">
              <input type="text" id="song" placeholder="Canción que quieres escuchar (opcional)">
            </div>
            <div class="row">
              <textarea id="note" placeholder="Mensaje para los novios (opcional)" rows="3"></textarea>
            </div>
            <div style="display:flex;gap:8px;align-items:center">
              <button type="submit" class="btn">Enviar RSVP</button>
              <button type="button" id="downloadCsv" class="btn secondary">Descargar CSV</button>
            </div>
          </form>

          <div style="margin-top:12px;color:var(--muted);font-size:13px">Respuestas recibidas:</div>
          <div id="responses" class="rsvp-list">-- sin respuestas aún --</div>
        </div>

        <div class="card" style="margin-top:14px">
          <h3>Mapa</h3>
          <!-- Sustituye el src del iframe con tu localización de Google Maps -->
          <iframe class="map" src="https://www.google.com/maps/embed?pb=!1m18!" allowfullscreen="" loading="lazy"></iframe>
        </div>
      </aside>
    </div>

    <footer>
      <div>¿Necesitas personalizar colores, tipografías o integrar un formulario real? Puedo hacerlo por ti.</div>
    </footer>
  </div>

  <script>
    // Guardar respuestas en localStorage y permitir exportar CSV
    const form = document.getElementById('rsvpForm');
    const responsesEl = document.getElementById('responses');
    const downloadBtn = document.getElementById('downloadCsv');

    function loadResponses(){
      const raw = localStorage.getItem('rsvp_responses');
      return raw ? JSON.parse(raw) : [];
    }
    function saveResponses(arr){
      localStorage.setItem('rsvp_responses', JSON.stringify(arr));
    }
    function renderResponses(){
      const arr = loadResponses();
      if(!arr.length){ responsesEl.textContent = '-- sin respuestas aún --'; return }
      responsesEl.innerHTML = '';
      arr.forEach((r,i)=>{
        const div = document.createElement('div');
        div.style.padding = '8px';
        div.style.borderBottom = '1px solid #f1f1f1';
        div.innerHTML = `<strong>${escapeHtml(r.name)}</strong> — ${escapeHtml(r.attend)} | Acomp.: ${escapeHtml(String(r.guests||0))} <div style="font-size:13px;color:#666">${escapeHtml(r.meal || '')} ${r.song? ' · 🎵 '+escapeHtml(r.song):''} ${r.note? '<br>'+escapeHtml(r.note):''}</div>`;
        responsesEl.appendChild(div);
      });
    }

    function escapeHtml(s){ return String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":"&#39;"})[c]) }

    form.addEventListener('submit', e =>{
      e.preventDefault();
      const data = {
        name: document.getElementById('name').value.trim(),
        attend: document.getElementById('attend').value,
        guests: document.getElementById('guests').value || '0',
        meal: document.getElementById('meal').value,
        song: document.getElementById('song').value,
        note: document.getElementById('note').value,
        time: new Date().toISOString()
      };
      if(!data.name || !data.attend){ alert('Por favor, indica tu nombre y si vas a asistir.'); return }
      const arr = loadResponses();
      arr.push(data);
      saveResponses(arr);
      renderResponses();
      form.reset();
      alert('Gracias — tu respuesta ha sido registrada.');
    });

    downloadBtn.addEventListener('click', ()=>{
      const arr = loadResponses();
      if(!arr.length){ alert('No hay respuestas para descargar.'); return }
      const header = ['name','attend','guests','meal','song','note','time'];
      const csv = [header.join(',')].concat(arr.map(r => header.map(k => `"${String(r[k]||'').replace(/"/g,'""')}"`).join(','))).join('\n');
      const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'rsvp_responses.csv'; a.click(); URL.revokeObjectURL(url);
    });

    // Inicializar
    renderResponses();
  </script>
</body>
</html>
