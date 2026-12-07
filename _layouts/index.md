---
layout: default
title: Soham Khadse
---

# Soham Khadse

My Cave

* info
  * [about me](/about)
  * [motivation ](/motivation/)
  * [webgpu inference lab](/lab/)
  * [ai silicon roofline calculator](/tools/roofline/)
  * [linkedin](https://linkedin.com/in/soham-khadse-)
    
* Blogs by category
  * Custom AI Silicon & VLSI - Will keep on updating this as I go through
    * 2026-11-30 [reconfigurable spatial tensor dataflow engine]({% post_url 2026-11-30-spatial-tensor-dataflow %})
    * 2026-11-28 [vericoder: enhancing llm-based rtl code generation through functional correctness validation]({% post_url 2026-11-28-vericoder-functional-rtl-generation %})
  * LMs - Data, Model, Training, and Inference
    * 2026-11-29 [flashattention: fast and memory-efficient exact attention with io-awareness]({% post_url 2026-11-29-flashattention-io-aware-exact-attention %})
  * Speech - Audio ML
    * 2026-11-30 [stable audio: fast timing-conditioned latent audio diffusion]({% post_url 2026-11-30-stable-audio-latent-diffusion %})
  * Miscellaneous & Fun
* [all categories](/categories/)

<ul>
  <li>
    <strong>Projects &amp; Work</strong>
    <ul>
      <li>Reconfigurable Spatial Tensor Dataflow Engine <em>(Filed Patent)</em></li>
      <li><a href="/projects/linux-network-telemetry-daemon/">Linux Kernel Network Telemetry &amp; Packet Anomaly Daemon</a> <em>(C++17 · Linux /proc · Netlink · epoll · TCP/IP)</em></li>
      <li><a href="/projects/lock-free-l3-order-book/">Lock-Free L3 Limit Order Book &amp; Matching Engine Simulator</a> <em>(C++20 · Cache-Line Alignment · Deterministic Replay)</em></li>
      <li><a href="/projects/inline-pre-trade-risk-gateway/">Inline Pre-Trade Risk &amp; Kill-Switch Gateway</a> <em>(C++20 · Branchless · Atomics · Token Bucket)</em></li>
      <li><a href="/projects/udp-multicast-ab-feed-arbitrator/">Redundant UDP Multicast A/B Feed Arbitrator &amp; Gap-Recovery Engine</a> <em>(C++20 · UDP Multicast · epoll / recvmmsg · Lock-Free Bitmask)</em></li>
    </ul>
  </li>
  
 <ul>
  <li>
    <strong>Quant Feed</strong>
    <span id="sys-feed-status" style="opacity:0.75; font-size:0.9em;">(syncing...)</span>
    <a href="#" id="sys-sync-now" style="font-size:0.9em;">[sync now]</a>
    <ul id="sys-feed-list">
      <li>Loading real-time posts from HRT Tech Blog, LWN.net &amp; Cloudflare...</li>
    </ul>
  </li>
</ul>

<script>
(function () {
  const statusEl = document.getElementById("sys-feed-status");
  const listEl   = document.getElementById("sys-feed-list");
  const syncBtn  = document.getElementById("sys-sync-now");
  let countdown  = 60;

  function formatIST(d) {
    return d.toLocaleString("en-CA", {
      timeZone: "Asia/Kolkata",
      year: "numeric", month: "2-digit", day: "2-digit",
      hour: "2-digit", minute: "2-digit", hour12: false
    }).replace(",", "") + " IST";
  }

  function timeAgo(d) {
    const sec = Math.max(0, Math.floor((Date.now() - d.getTime()) / 1000));
    if (sec < 60) return "just now";
    const min = Math.floor(sec / 60);
    if (min < 60) return min + "m ago";
    const hr = Math.floor(min / 60);
    if (hr < 24) return hr + "h ago";
    return Math.floor(hr / 24) + "d ago";
  }

  async function fetchWithTimeout(url, ms = 4500) {
    const ctrl = new AbortController();
    const t = setTimeout(() => ctrl.abort(), ms);
    try {
      const res = await fetch(url, { signal: ctrl.signal });
      return res.ok ? await res.json() : null;
    } catch {
      return null;
    } finally {
      clearTimeout(t);
    }
  }

  // Native CORS API (instant, no rate limits): Quant, Low-Latency C++, Linux & AI Systems
  async function fetchHN(query, label) {
    const url = "https://hn.algolia.com/api/v1/search_by_date?tags=story&hitsPerPage=4&query=" + encodeURIComponent(query);
    const data = await fetchWithTimeout(url);
    if (!data || !data.hits) return [];
    return data.hits
      .filter(h => h.title && (h.url || h.objectID))
      .map(h => ({
        source: label,
        title: h.title,
        link: h.url || ("https://news.ycombinator.com/item?id=" + h.objectID),
        date: new Date(h.created_at)
      }));
  }

  // RSS2JSON with strict timeout for Jane Street & Hugging Face
  async function fetchRSS(rssUrl, label) {
    const url = "https://api.rss2json.com/v1/api.json?rss_url=" + encodeURIComponent(rssUrl);
    const data = await fetchWithTimeout(url);
    if (!data || data.status !== "ok" || !data.items) return [];
    return data.items.slice(0, 2).map(i => ({
      source: label,
      title: i.title,
      link: i.link,
      date: new Date(i.pubDate.replace(" ", "T") + "Z")
    }));
  }

  async function syncFeeds() {
    if (!statusEl || !listEl) return;
    statusEl.textContent = "(syncing...)";

    const results = await Promise.all([
      fetchHN("quant OR HFT OR trading OR orderbook", "Quant"),
      fetchHN("C++20 OR Linux kernel OR epoll OR low latency", "Systems"),
      fetchHN("LLM inference OR CUDA OR AI systems", "AI"),
      fetchRSS("https://blog.janestreet.com/feed.xml", "Jane Street"),
      fetchRSS("https://huggingface.co/blog/feed.xml", "Hugging Face")
    ]);

    const seen = new Set();
    const items = results
      .flat()
      .filter(i => i && !isNaN(i.date) && !seen.has(i.link) && seen.add(i.link))
      .sort((a, b) => b.date - a.date)
      .slice(0, 8);

    if (!items.length) {
      listEl.innerHTML = "<li>Feed temporarily unavailable — click [sync now] to retry.</li>";
    } else {
      listEl.innerHTML = items.map(item => `
        <li>
          <span>${formatIST(item.date)} (${timeAgo(item.date)})</span>
          <strong>[${item.source}]</strong>
          <a href="${item.link}" target="_blank" rel="noopener">${item.title}</a>
        </li>
      `).join("");
    }

    countdown = 60;
    statusEl.textContent = "· synced " + formatIST(new Date()) + " · next sync in " + countdown + "s";
  }

  if (syncBtn) {
    syncBtn.addEventListener("click", (e) => {
      e.preventDefault();
      syncFeeds();
    });
  }

  syncFeeds();
  setInterval(() => {
    countdown = Math.max(0, countdown - 1);
    if (countdown === 0) syncFeeds();
    else if (statusEl && !statusEl.textContent.includes("syncing")) {
      statusEl.textContent = "· next sync in " + countdown + "s";
    }
  }, 1000);
})();
</script>


{% comment %}
  * [Traffic Sign Recognition and AutoML](/projects/traffic-sign-recognition/)
  * [Automotive CAN 2.0B / RS-485 ECU Telemetry Node](/projects/automotive-can-ecu/) *(STM32 · 4-Layer KiCad PCB)*
  * [Electro-Hydraulic PLC & Drive Control System](/projects/electro-hydraulic-plc/) *(IEC 61131-3 ST/LD · Modbus TCP/IP)*
{% endcomment %}
