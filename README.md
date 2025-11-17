<keyexhtml>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Keyword Extraction — Top Trending Cyber Threats</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#9aa4b2;--accent:#06b6d4;--glass:rgba(255,255,255,0.03)}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial}
    body{background:linear-gradient(180deg,#071127 0%,#071827 100%);color:#e6eef6;padding:28px}
    .wrap{max-width:1100px;margin:0 auto}
    header{display:flex;align-items:center;gap:16px;margin-bottom:20px}
    .logo{width:64px;height:64px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700}
    h1{margin:0;font-size:20px}
    p.lead{color:var(--muted);margin:6px 0 0}

    .grid{display:grid;grid-template-columns:1fr 360px;gap:20px}
    .card{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 18px rgba(2,6,23,0.6);}
    label{display:block;font-size:13px;color:var(--muted);margin-bottom:8px}
    textarea{width:100%;min-height:220px;background:var(--glass);border:1px solid rgba(255,255,255,0.03);color:inherit;padding:12px;border-radius:8px;resize:vertical}
    input[type=text]{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    button{background:linear-gradient(90deg,#06b6d4,#7c3aed);border:none;color:#061223;padding:10px 12px;border-radius:9px;cursor:pointer;font-weight:600}
    button.secondary{background:transparent;border:1px solid rgba(255,255,255,0.05);color:var(--muted)}
    .results{margin-top:12px}
    .chips{display:flex;flex-wrap:wrap;gap:8px}
    .chip{background:rgba(255,255,255,0.03);padding:8px 10px;border-radius:999px;font-size:13px}
    .list{margin-top:12px}
    table{width:100%;border-collapse:collapse}
    td,th{padding:8px 6px;border-bottom:1px dashed rgba(255,255,255,0.03);text-align:left}

    .wordcloud{margin-top:12px;min-height:160px;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);border-radius:8px;padding:12px;display:flex;flex-wrap:wrap;gap:8px;align-items:flex-start}
    .wc-item{font-weight:700;opacity:0.95}

    footer{margin-top:18px;color:var(--muted);font-size:13px}

    @media (max-width:980px){.grid{grid-template-columns:1fr;}.logo{width:56px;height:56px}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">KE</div>
      <div>
        <h1>Keyword Extraction — Identify Top Trending Cyber Threats</h1>
        <p class="lead">Paste article text or RSS feed content to extract threat keywords and CVE identifiers. This demo runs entirely in your browser (frequency + regex). For production, use server-side NLP (KeyBERT/BERT).</p>
      </div>
    </header>

    <div class="grid">
      <main>
        <div class="card">
          <label for="articles">1) Paste one or more cybersecurity article texts (or summaries)</label>
          <textarea id="articles" placeholder="Paste article content here... (multiple articles separated by \n\n)"></textarea>

          <div style="display:flex;gap:10px;margin-top:10px;">
            <div style="flex:1">
              <label for="minWords">Min phrase words (for multi-word phrases)</label>
              <input id="minWords" type="text" value="1" />
            </div>
            <div style="width:160px">
              <label for="topN">Top N keywords</label>
              <input id="topN" type="text" value="10" />
            </div>
          </div>

          <div class="controls">
            <button id="extractBtn">Extract Keywords & CVEs</button>
            <button class="secondary" id="clearBtn">Clear</button>
            <button class="secondary" id="exampleBtn">Load Example Articles</button>
            <button class="secondary" id="exportBtn">Export CSV</button>
          </div>

          <div class="results" id="results">
            <!-- results injected here -->
          </div>
        </div>

        <div class="card" style="margin-top:16px;">
          <h3 style="margin:0 0 8px">Notes & Guidance</h3>
          <ul style="color:var(--muted);line-height:1.6;margin:6px 0;padding-left:18px">
            <li>This in-browser extractor uses tokenization, stopword removal, and simple n-gram counting to find frequent terms and phrases.</li>
            <li>It includes a CVE regex matcher: <code>CVE-YYYY-NNNN</code> (supports 4–7 digits in the ID).</li>
            <li>For production-quality semantic keywords and disambiguation, run KeyBERT or TextRank server-side.</li>
          </ul>
        </div>

      </main>

      <aside>
        <div class="card">
          <h3 style="margin:0 0 6px">Detected CVEs</h3>
          <div id="cveList" class="list" style="max-height:220px;overflow:auto;color:var(--muted)"></div>
        </div>

        <div class="card" style="margin-top:12px;">
          <h3 style="margin:0 0 6px">Top Keywords (quick view)</h3>
          <div id="topKeywords" class="chips" style="min-height:60px"></div>
        </div>

        <div class="card" style="margin-top:12px;">
          <h3 style="margin:0 0 6px">Word Cloud</h3>
          <div id="wordCloud" class="wordcloud"></div>
        </div>
      </aside>
    </div>

    <footer>
      Built for demo purposes — for better results connect to KeyBERT / spaCy / HuggingFace on the server. CVE regex: <code>CVE-\d{4}-\d{4,7}</code>
    </footer>
  </div>

  <script>
    // Basic stopwords list (shortened for demo). Expand as needed.
    const STOPWORDS = new Set((`a,about,above,after,again,against,all,am,an,and,any,are,as,at,be,because,been,before,being,below,between,both,but,by,could,did,do,does,doing,down,during,each,few,for,from,further,had,has,have,having,he,her,here,hers,herself,him,himself,his,how,i,if,in,into,is,it,its,itself,just,me,more,most,my,myself,no,nor,not,now,of,off,on,once,only,or,other,our,ours,ourselves,out,over,own,same,she,should,so,some,such,than,that,the,their,theirs,them,themselves,then,there,these,they,this,those,through,to,too,under,until,up,very,was,we,were,what,when,where,which,while,who,whom,why,will,with,you,your,yours,yourself,yourselves`).split(','));

    function cleanText(text){
      // remove urls, html tags, punctuation (keep hyphens), numbers aside from CVEs
      return text
        .replace(/<[^>]*>/g,' ')
        .replace(/https?:\/\/[\S]+/g,' ')
        .replace(/\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b/g,' ')
        .replace(/[\u2018\u2019\u201c\u201d]/g,'"')
        .replace(/["'(),:;.!?\\/\\[\\]{}<>|@#%^&*~+=`]/g,' ')
        .replace(/\s+/g,' ')
        .trim();
    }

    function extractCves(text){
      const pattern = /CVE-\d{4}-\d{4,7}/gi;
      const matches = text.match(pattern) || [];
      // normalize uppercase and unique
      return [...new Set(matches.map(m => m.toUpperCase()))];
    }

    function getNGrams(tokens, n){
      const grams = [];
      for(let i=0;i<=tokens.length-n;i++){
        grams.push(tokens.slice(i,i+n).join(' '));
      }
      return grams;
    }

    function extractKeywords(text, topN=10, minWords=1){
      const cleaned = cleanText(text.toLowerCase());
      const tokens = cleaned.split(/\s+/).filter(t=>t && !STOPWORDS.has(t) && !/^cve-\d{4}-\d{4,7}$/.test(t));
      const counts = new Map();

      // single words and multi-word phrases up to 3 words
      for(let n=minWords; n<=3; n++){
        const grams = getNGrams(tokens, n);
        grams.forEach(g=>{
          // skip grams that are all stopwords or too short
          const parts = g.split(' ');
          if(parts.some(p=>p.length<=1)) return;
          const key = g.trim();
          counts.set(key, (counts.get(key)||0)+1);
        });
      }

      // convert and sort
      const arr = Array.from(counts.entries()).sort((a,b)=>b[1]-a[1]);
      // filter out overly-generic tokens
      const filtered = arr.filter(([k,v])=>k.length>2 && !['security','attack','attacks','threat','threats','vulnerability','vulnerabilities'].includes(k));
      return filtered.slice(0,topN).map(([k,v])=>({keyword:k, freq:v}));
    }

    function renderResults(keywords, cves, rawText){
      const results = document.getElementById('results');
      const topKeywordsDiv = document.getElementById('topKeywords');
      const cveListDiv = document.getElementById('cveList');
      const wordCloudDiv = document.getElementById('wordCloud');

      // Top keywords list
      results.innerHTML = '';
      const heading = document.createElement('h3'); heading.textContent = 'Extraction Results'; results.appendChild(heading);

      const table = document.createElement('table');
      const thead = document.createElement('thead'); thead.innerHTML = '<tr><th>Keyword / Phrase</th><th>Frequency</th></tr>'; table.appendChild(thead);
      const tbody = document.createElement('tbody');
      keywords.forEach(k=>{
        const tr = document.createElement('tr');
        tr.innerHTML = `<td>${k.keyword}</td><td>${k.freq}</td>`;
        tbody.appendChild(tr);
      });
      table.appendChild(tbody);
      results.appendChild(table);

      // populate quick view chips
      topKeywordsDiv.innerHTML = '';
      keywords.slice(0,8).forEach(k=>{
        const span = document.createElement('span'); span.className='chip'; span.textContent = `${k.keyword} (${k.freq})`; topKeywordsDiv.appendChild(span);
      });

      // CVE list
      cveListDiv.innerHTML = '';
      if(cves.length===0){ cveListDiv.textContent = 'No CVE identifiers detected.' } else {
        const ul = document.createElement('ul'); ul.style.paddingLeft='18px'; ul.style.margin=0; ul.style.color='var(--muted)';
        cves.forEach(c=>{ const li=document.createElement('li'); li.textContent = c; ul.appendChild(li); });
        cveListDiv.appendChild(ul);
      }

      // Word cloud simple sizing
      wordCloudDiv.innerHTML = '';
      if(keywords.length===0){ wordCloudDiv.textContent='No keywords to show.'; return; }
      const maxFreq = Math.max(...keywords.map(k=>k.freq));
      keywords.forEach(k=>{
        const span = document.createElement('span'); span.className='wc-item';
        const size = 14 + Math.round((k.freq/maxFreq)*28);
        span.style.fontSize = size + 'px';
        span.textContent = k.keyword;
        wordCloudDiv.appendChild(span);
      });
    }

    document.getElementById('extractBtn').addEventListener('click', ()=>{
      const raw = document.getElementById('articles').value || '';
      if(!raw.trim()){ alert('Please paste article text first.'); return; }
      const topN = Math.max(1, parseInt(document.getElementById('topN').value||10));
      const minWords = Math.max(1, parseInt(document.getElementById('minWords').value||1));

      const cves = extractCves(raw);

      // combine articles separated by blank line - treat as one corpus here
      const keywords = extractKeywords(raw, topN, minWords);

      renderResults(keywords, cves, raw);

      // store last extraction for export
      window._lastExtraction = {keywords, cves};
    });

    document.getElementById('clearBtn').addEventListener('click', ()=>{
      document.getElementById('articles').value='';
      document.getElementById('results').innerHTML='';
      document.getElementById('topKeywords').innerHTML='';
      document.getElementById('cveList').innerHTML='';
      document.getElementById('wordCloud').innerHTML='';
    });

    document.getElementById('exampleBtn').addEventListener('click', ()=>{
      const example = `Ransomware-as-a-Service families have been observed advertising new features. The latest campaigns deliver ransomware via phishing emails that use AI-generated messages to bypass filters. CVE-2024-3094 and CVE-2023-23397 were cited as exploited vulnerabilities.\n\nResearchers also reported supply-chain attacks and data exfiltration campaigns targeting cloud misconfigurations. Botnet operations increased, and credential harvesting remains a common technique. Zero-day exploit disclosures continue to surge.`;
      document.getElementById('articles').value = example;
    });

    document.getElementById('exportBtn').addEventListener('click', ()=>{
      const data = window._lastExtraction;
      if(!data){ alert('No extraction available. Run extract first.'); return; }
      let csv = 'keyword,frequency\n';
      data.keywords.forEach(k=> csv += `"${k.keyword.replace(/"/g,'""')}",${k.freq}\n`);
      if(data.cves && data.cves.length){ csv += '\nCVE IDs\n'; data.cves.forEach(c=> csv += c + '\n'); }
      const blob = new Blob([csv], {type:'text/csv'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'extraction_results.csv'; a.click(); URL.revokeObjectURL(url);
    });

  </script>
</body>
</html>
