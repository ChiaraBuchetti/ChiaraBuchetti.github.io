---
title: "因材施教 – Insegnare secondo le qualità di ciascuno: una didattica del cinese sempre più inclusiva"
date: 2026-12-04 10:00:00
categories: [Formazione]
tags: [cinese, DSA, formazione, inclusione, didattica, UNISTRASI, ANIC]
published: true
excerpt: "Resoconto dell’incontro UNISTRASI–ANIC del 3 dicembre 2026: storia, accessibilità, DSA e tre pubblicazioni open access sulla didattica del cinese."
image:
  path: "/assets/images/social/post-2026-12-04-yin-cai-shi-jiao.png"
  width: 1200
  height: 630
header:
  teaser: "/assets/images/social/post-2026-12-04-yin-cai-shi-jiao.png"
---

<figure style="margin:0 0 2.5rem;border-radius:var(--radius-s,.75rem);overflow:hidden;box-shadow:0 2px 16px rgba(0,0,0,.14);">
  <img src="/assets/images/posts/yin-cai-shi-jiao-locandina.jpg"
       alt="Locandina dell’incontro 因材施教 – Insegnare secondo le qualità di ciascuno, UNISTRASI–ANIC, 3 dicembre 2026"
       style="width:100%;display:block;">
</figure>

<p class="lead">Si è svolto il 3 dicembre 2026 l’incontro di formazione <b>«因材施教 – Insegnare secondo le qualità di ciascuno»</b>b>, organizzato dall’Università per Stranieri di Siena (UNISTRASI) in collaborazione con <a href="https://www.anicdocentidicinese.it/" target="_blank" rel="noopener">ANIC (Associazione Nazionale Insegnanti di Cinese)</a>.</p>

Un interessante pomeriggio di confronto e approfondimento dedicato alla didattica della lingua cinese, con particolare attenzione all’accessibilità, all’inclusione e alla necessità di sviluppare strategie di insegnamento capaci di rispondere alle diverse caratteristiche degli studenti.

Ho avuto il piacere di aprire gli interventi con <b>una panoramica storica sull’insegnamento della lingua cinese in Italia nelle scuole e nelle università</b>, ripercorrendone la diffusione, le principali tappe di sviluppo e le trasformazioni che hanno contribuito a delineare il panorama attuale. Un’occasione per riflettere sui progressi compiuti e sulle sfide che attendono ancora il settore.

<div id="pdf-viewer-yin" style="margin:1.5rem 0 2rem;border-radius:var(--radius-s,.75rem);overflow:hidden;box-shadow:0 2px 16px rgba(0,0,0,.14);background:var(--ink,#17182B);">
<div style="display:flex;align-items:center;justify-content:space-between;gap:.75rem;padding:.65rem 1rem;border-bottom:1px solid rgba(255,255,255,.08);">
<button id="pdf-prev-yin" aria-label="Pagina precedente" style="cursor:pointer;border:none;background:#E8412C;color:#fff;border-radius:50%;width:34px;height:34px;font-size:1.1rem;display:flex;align-items:center;justify-content:center;flex-shrink:0;">&#8592;</button>
<span id="pdf-info-yin" style="font-size:.85rem;font-weight:600;color:rgba(255,255,255,.6);flex:1;text-align:center;">caricamento…</span>
<button id="pdf-next-yin" aria-label="Pagina successiva" style="cursor:pointer;border:none;background:#E8412C;color:#fff;border-radius:50%;width:34px;height:34px;font-size:1.1rem;display:flex;align-items:center;justify-content:center;flex-shrink:0;">&#8594;</button>
<a href="/assets/materiali/didattica-cinese-20261204.pdf" download title="Scarica PDF" style="flex-shrink:0;margin-left:.5rem;font-size:.8rem;font-weight:700;color:#E8412C;text-decoration:none;">&#8681; PDF</a>
</div>
<div style="background:#1a1b2e;display:flex;align-items:center;justify-content:center;min-height:200px;">
<canvas id="pdf-canvas-yin" style="max-width:100%;display:block;"></canvas>
</div>
</div>
<script>
(function() {
  var PDFURL = '/assets/materiali/didattica-cinese-20261204.pdf';
  var WORKERURL = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  var LIBURL = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js';
  var doc = null, cur = 1, rendering = false;
  var canvas = document.getElementById('pdf-canvas-yin');
  var ctx = canvas.getContext('2d');
  var info = document.getElementById('pdf-info-yin');
  var btnP = document.getElementById('pdf-prev-yin');
  var btnN = document.getElementById('pdf-next-yin');
  function render(n) {
    if (!doc || rendering) return;
    rendering = true;
    doc.getPage(n).then(function(page) {
      var w = canvas.parentElement.clientWidth - 4;
      var vp = page.getViewport({scale: w / page.getViewport({scale:1}).width});
      canvas.width = vp.width; canvas.height = vp.height;
      page.render({canvasContext: ctx, viewport: vp}).promise.then(function() {
        rendering = false;
        info.textContent = n + ' / ' + doc.numPages;
        btnP.disabled = (n <= 1);
        btnN.disabled = (n >= doc.numPages);
      });
    });
  }
  function init() {
    var lib = window.pdfjsLib;
    if (!lib) { info.textContent = 'PDF.js non disponibile'; return; }
    lib.GlobalWorkerOptions.workerSrc = WORKERURL;
    lib.getDocument(PDFURL).promise.then(function(pdf) {
      doc = pdf; render(1);
    }).catch(function(e) { info.textContent = 'Errore: ' + e.message; });
  }
  btnP.addEventListener('click', function() { if (cur > 1) render(--cur); });
  btnN.addEventListener('click', function() { if (doc && cur < doc.numPages) render(++cur); });
  if (window.pdfjsLib) { init(); }
  else {
    var s = document.createElement('script');
    s.src = LIBURL; s.onload = init;
    s.onerror = function() { info.textContent = 'Impossibile caricare PDF.js'; };
    document.head.appendChild(s);
  }
})();
</script>


Gli interventi successivi hanno spostato l’attenzione su un tema fondamentale per chi insegna cinese oggi: <b>come rendere l’apprendimento accessibile anche agli studenti con DSA, in particolare si è parlato di dislessia e disgrafia.</b> Attraverso contributi e riflessioni delle docenti <b>Nicoletta Cirota</b>, <b>Sara Sanna</b> e <b>Irene Verzì</b>, si è parlato di difficoltà specifiche, strategie didattiche e possibili strumenti per valorizzare le potenzialità di ciascun apprendente, superando un modello di insegnamento uguale per tutti.

L’incontro ha rappresentato anche un’importante occasione per presentare tre pubblicazioni dedicate alla didattica del cinese, <b>tutte disponibili in open access</b>:

<div class="feature-grid" style="margin:1.2rem 0 2rem;">

  <div class="feature service-main tone-red">
    <h3><a href="https://edizioni.unistrasi.it/volume?id_sez=1324" target="_blank" rel="noopener">La didattica del cinese in Italia nelle scuole e nelle università</a></h3>
    <p>(UNISTRASI, 2025), a cura di Chiara Buchetti, Andrea Scibetta, Anna Di Toro e Carla Bagna.</p>
  </div>

  <div class="feature service-main tone-jade">
    <h3><a href="https://www.editricesapienza.it/book/11478" target="_blank" rel="noopener">Caratteri cinesi e dislessia</a></h3>
    <p>(La Sapienza, 2026), monografia di Irene Verzì.</p>
  </div>

  <div class="feature service-main tone-yellow">
    
    <h3><a href="https://edizioni.unistrasi.it/public/articoli/1920/files/didattica_cinese_def-1.pdf" target="_blank" rel="noopener">Proposte e strategie per una didattica accessibile e inclusiva del cinese</a></h3>
    <p>(UNISTRASI, 2026), a cura di Andrea Scibetta, Wang Mei-Hui e Davide Francolino.</p>
  </div>

</div>

> **Una curiosità:** il titolo dell’iniziativa, <span lang="zh">因材施教</span> *yīn cái shī jiào*, richiama un principio pedagogico di grande attualità: insegnare tenendo conto delle caratteristiche individuali di ciascuno: un principio che dovrebbe guidare le scelte didattiche di tutti i docenti, in particolare di coloro che insegnano lingua complessa come il cinese, perché insegnare non significa semplicemente trasmettere contenuti, ma <b>trovare le strategie giuste</b> affinché <b>ogni studente possa apprendere</b>, partecipare e raggiungere i propri obiettivi, <b>secondo le proprie possibilità e i propri tempi</b>.

Un sentito ringraziamento a UNISTRASI, ANIC e a tutti i relatori per questa preziosa occasione di condivisione e crescita professionale.
