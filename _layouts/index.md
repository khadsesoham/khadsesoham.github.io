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
  
* Recent Posts
  {% for post in site.posts limit:5 %}
  * {{ post.date | date: "%Y-%m-%d" }} [{{ post.title }}]({{ post.url }})
  {% endfor %}
<ul>
  <li> Industry Feed
    <span id="feed-status" style="color:#555; font-size:12px;">(initializing...)</span>
    <span id="feed-countdown" style="color:#777; font-size:12px;"></span>
    <a href="#" id="refresh-feed" style="font-size:12px;">[sync now]</a>
    <ul>
      <li>
        <details open>
          <summary style="cursor:pointer;">Superintelligence &amp; AI Industry </summary>
          <ul id="ai-live-feed">
            <li>Fetching fresh posts...</li>
          </ul>
        </details>
      </li>
      <li>
        <details open>
          <summary style="cursor:pointer;">Electronics &amp; Semiconductor Industry </summary>
          <ul id="elec-live-feed">
            <li>Fetching fresh posts...</li>
          </ul>
        </details>
      </li>
    </ul>
  </li>
</ul>
<script>
  let lastSyncedMinute = -1;

  async function loadIndustryFeed(hnQuery, fallbackTag, elementId) {
    const container = document.getElementById(elementId);
    const hnUrl = `https://hn.algolia.com/api/v1/search_by_date?query=${encodeURIComponent(hnQuery)}&tags=story&hitsPerPage=10`;

    try {
      const res = await fetch(hnUrl);
      if (!res.ok) throw new Error('HN fetch failed');
      const data = await res.json();
      if (!data.hits || data.hits.length === 0) throw new Error('Empty HN results');

      container.innerHTML = '';
      data.hits.forEach(item => {
        const link = item.url || `https://news.ycombinator.com/item?id=${item.objectID}`;
        const date = item.created_at ? item.created_at.slice(0, 10) : '';
        const li = document.createElement('li');
        li.innerHTML = `${date} <a href="${link}" target="_blank" rel="noopener noreferrer">${item.title}</a>`;
        container.appendChild(li);
      });
    } catch (err) {
      // Automatic CORS-safe fallback if HN Algolia is unreachable
      try {
        const fbRes = await fetch(`https://dev.to/api/articles?tag=${fallbackTag}&per_page=10`);
        const fbData = await fbRes.json();
        container.innerHTML = '';
        fbData.forEach(post => {
          const date = post.published_at ? post.published_at.slice(0, 10) : '';
          const li = document.createElement('li');
          li.innerHTML = `${date} <a href="${post.url}" target="_blank" rel="noopener noreferrer">${post.title}</a>`;
          container.appendChild(li);
        });
      } catch (fbErr) {
        container.innerHTML = '<li>Unable to load live feed right now.</li>';
      }
    }
  }

  async function refreshAllFeeds() {
    const status = document.getElementById('feed-status');
    status.textContent = '(syncing...)';

    await Promise.all([
      loadIndustryFeed('AI LLM AGI superintelligence', 'ai', 'ai-live-feed'),
      loadIndustryFeed('semiconductor chip ASIC VLSI electronics', 'hardware', 'elec-live-feed')
    ]);

    const istTime = new Date().toLocaleTimeString('en-GB', { timeZone: 'Asia/Kolkata', hour12: false });
    status.textContent = `(synced ${istTime} IST)`;
  }

  function tickFeedWithClock() {
    const now = new Date();
    const sec = now.getSeconds();
    const min = now.getMinutes();
    const remaining = 60 - sec;

    document.getElementById('feed-countdown').textContent = `· next sync in ${remaining}s`;

    if (sec === 0 && min !== lastSyncedMinute) {
      lastSyncedMinute = min;
      refreshAllFeeds();
    }
  }

  document.getElementById('refresh-feed').addEventListener('click', (e) => {
    e.preventDefault();
    refreshAllFeeds();
  });

  refreshAllFeeds();
  tickFeedWithClock();
  setInterval(tickFeedWithClock, 1000);
</script>

* Projects & Work

  * Reconfigurable Spatial Tensor Dataflow Engine *(Filed Patent)*
  * [Linux Kernel Network Telemetry & Packet Anomaly Daemon](/projects/linux-network-telemetry-daemon/) *(C++17 · Linux /proc · Netlink · epoll · TCP/IP)*
  * [Lock-Free L3 Limit Order Book & Matching Engine Simulator](/projects/lock-free-l3-order-book/) *(C++20 · Cache-Line Alignment · Deterministic Replay)*
  * [Inline Pre-Trade Risk & Kill-Switch Gateway](/projects/inline-pre-trade-risk-gateway/) *(C++20 · Branchless · Atomics · Token Bucket)*
  * [Redundant UDP Multicast A/B Feed Arbitrator & Gap-Recovery Engine](/projects/udp-multicast-ab-feed-arbitrator/) *(C++20 · UDP Multicast · epoll / recvmmsg · Lock-Free Bitmask)*
{% comment %}
  * [Traffic Sign Recognition and AutoML](/projects/traffic-sign-recognition/)
  * [Automotive CAN 2.0B / RS-485 ECU Telemetry Node](/projects/automotive-can-ecu/) *(STM32 · 4-Layer KiCad PCB)*
  * [Electro-Hydraulic PLC & Drive Control System](/projects/electro-hydraulic-plc/) *(IEC 61131-3 ST/LD · Modbus TCP/IP)*
{% endcomment %}
