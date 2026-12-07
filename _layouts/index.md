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

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; align-items: start; margin: 1.5rem 0;">
  <div>
    <strong>Projects &amp; Work</strong>
    <ul>
      <li>Reconfigurable Spatial Tensor Dataflow Engine <em>(Filed Patent)</em></li>
      <li><a href="/projects/linux-network-telemetry-daemon/">Linux Kernel Network Telemetry &amp; Packet Anomaly Daemon</a> <em>(C++17 · Linux /proc · Netlink · epoll · TCP/IP)</em></li>
      <li><a href="/projects/lock-free-l3-order-book/">Lock-Free L3 Limit Order Book &amp; Matching Engine Simulator</a> <em>(C++20 · Cache-Line Alignment · Deterministic Replay)</em></li>
      <li><a href="/projects/inline-pre-trade-risk-gateway/">Inline Pre-Trade Risk &amp; Kill-Switch Gateway</a> <em>(C++20 · Branchless · Atomics · Token Bucket)</em></li>
      <li><a href="/projects/udp-multicast-ab-feed-arbitrator/">Redundant UDP Multicast A/B Feed Arbitrator &amp; Gap-Recovery Engine</a> <em>(C++20 · UDP Multicast · epoll / recvmmsg · Lock-Free Bitmask)</em></li>
    </ul>
  </div>
  
 <ul>
  <li>
    <strong>Recent Posts</strong>
    <span id="site-post-clock" style="opacity:0.7; font-size:0.9em;"></span>
    <ul id="local-recent-posts">
      {% for post in site.posts limit:5 %}
      <li>
        <span class="post-ts" data-iso="{{ post.date | date_to_xmlschema }}">
          {{ post.date | date: "%Y-%m-%d" }}
        </span>
        <a href="{{ post.url }}">{{ post.title }}</a>
      </li>
      {% endfor %}
    </ul>
  </li>

  <li>
    <strong>Live Systems Feed</strong>
    <span id="sys-feed-status" style="opacity:0.75; font-size:0.9em;">(syncing...)</span>
    <a href="#" id="sys-sync-now" style="font-size:0.9em;">[sync now]</a>
    <ul id="sys-feed-list">
      <li>Loading real-time posts from HRT Tech Blog, LWN.net &amp; Cloudflare...</li>
    </ul>
  </li>
</ul>

<script>
(function () {
  const FEEDS = [
    { name: "HRT Tech",   url: "https://www.hudsonrivertrading.com/hrtbeat/feed/" },
    { name: "LWN Kernel", url: "https://lwn.net/headlines/newrss" },
    { name: "Cloudflare", url: "https://blog.cloudflare.com/tag/engineering/rss/" }
  ];

  const statusEl = document.getElementById("sys-feed-status");
  const listEl   = document.getElementById("sys-feed-list");
  const syncBtn  = document.getElementById("sys-sync-now");
  const clockEl  = document.getElementById("site-post-clock");

  let countdown = 60;

  function formatIST(dateObj) {
    return dateObj.toLocaleString("en-CA", {
      timeZone: "Asia/Kolkata",
      year: "numeric", month: "2-digit", day: "2-digit",
      hour: "2-digit", minute: "2-digit", hour12: false
    }).replace(",", "") + " IST";
  }

  function timeAgo(dateObj) {
    const sec = Math.max(0, Math.floor((Date.now() - dateObj.getTime()) / 1000));
    if (sec < 60) return "just now";
    const min = Math.floor(sec / 60);
    if (min < 60) return min + "m ago";
    const hr = Math.floor(min / 60);
    if (hr < 24) return hr + "h ago";
    return Math.floor(hr / 24) + "d ago";
  }

  function updateLocalPostTimes() {
    if (clockEl) clockEl.textContent = " · Site Time: " + formatIST(new Date());
    document.querySelectorAll(".post-ts").forEach(el => {
      const d = new Date(el.getAttribute("data-iso"));
      if (!isNaN(d)) {
        el.textContent = d.toISOString().slice(0, 10) + " (" + timeAgo(d) + ")";
      }
    });
  }

  async function fetchFeed(feed) {
    const api = "https://api.rss2json.com/v1/api.json?rss_url=" + encodeURIComponent(feed.url);
    const res = await fetch(api);
    if (!res.ok) return [];
    const data = await res.json();
    if (data.status !== "ok" || !data.items) return [];
    return data.items.slice(0, 3).map(item => ({
      source: feed.name,
      title: item.title,
      link: item.link,
      date: new Date(item.pubDate.replace(" ", "T") + "Z")
    }));
  }

  async function syncFeeds() {
    statusEl.textContent = "(syncing...)";
    try {
      const results = await Promise.allSettled(FEEDS.map(fetchFeed));
      const items = results
        .filter(r => r.status === "fulfilled")
        .flatMap(r => r.value)
        .filter(i => !isNaN(i.date))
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
    } catch (e) {
      statusEl.textContent = "(sync error)";
    }
  }

  syncBtn.addEventListener("click", (e) => {
    e.preventDefault();
    syncFeeds();
  });

  updateLocalPostTimes();
  syncFeeds();

  setInterval(() => {
    updateLocalPostTimes();
    countdown = Math.max(0, countdown - 1);
    if (countdown === 0) {
      syncFeeds();
    } else if (!statusEl.textContent.includes("syncing")) {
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
