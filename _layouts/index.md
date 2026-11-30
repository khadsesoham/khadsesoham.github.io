---
layout: default
title: Soham Khadse
---

# Soham Khadse

My Cave

* info
  * [about me](/about)
  * [motivation ](/motivation/)
  * [linkedin](https://linkedin.com/in/soham-khadse-)
* Blogs by category
  * Custom AI Silicon & VLSI
    * 2026-11-30 [reconfigurable spatial tensor dataflow engine](/2026/11/30/spatial-tensor-dataflow/)
  * Systems & Low-Latency Infrastructure
    * 2026-11-30 [logengine: 850k+ lines/sec concurrent log indexing in c++17](/2026/11/30/logengine-architecture/)
* Recent Posts
  {% for post in site.posts limit:5 %}
  * {{ post.date | date: "%Y-%m-%d" }} [{{ post.title }}]({{ post.url }})
  {% endfor %}
<ul>
  <li>Live Industry Feed
    <span id="feed-status" style="color:#555; font-size:12px;">(initializing...)</span>
    <span id="feed-countdown" style="color:#777; font-size:12px;"></span>
    <a href="#" id="refresh-feed" style="font-size:12px;">[sync now]</a>
    <ul>
      <li>
        <details open>
          <summary style="cursor:pointer;">Superintelligence &amp; AI Industry (10)</summary>
          <ul id="ai-live-feed">
            <li>Fetching fresh posts...</li>
          </ul>
        </details>
      </li>
      <li>
        <details open>
          <summary style="cursor:pointer;">Electronics &amp; Semiconductor Industry (10)</summary>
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

  async function loadIndustryFeed(query, elementId) {
    const container = document.getElementById(elementId);
    // Cache-busting timestamp ensures fresh results every single sync
    const url = `https://hn.algolia.com/api/v1/search_by_date?query=${encodeURIComponent(query)}&tags=story&hitsPerPage=10&_t=${Date.now()}`;

    try {
      const res = await fetch(url, { cache: 'no-store' });
      const data = await res.json();
      container.innerHTML = '';

      data.hits.forEach(item => {
        const link = item.url || `https://news.ycombinator.com/item?id=${item.objectID}`;
        const date = item.created_at ? item.created_at.slice(0, 10) : '';
        const li = document.createElement('li');
        li.innerHTML = `${date} <a href="${link}" target="_blank" rel="noopener noreferrer">${item.title}</a>`;
        container.appendChild(li);
      });
    } catch (err) {
      container.innerHTML = '<li>Unable to load live feed right now.</li>';
    }
  }

  async function refreshAllFeeds() {
    const status = document.getElementById('feed-status');
    status.textContent = '(syncing...)';

    await Promise.all([
      loadIndustryFeed('superintelligence OR AGI OR "AI model" OR LLM OR DeepMind OR OpenAI', 'ai-live-feed'),
      loadIndustryFeed('semiconductor OR ASIC OR VLSI OR chip OR foundry OR electronics OR FPGA', 'elec-live-feed')
    ]);

    const istTime = new Date().toLocaleTimeString('en-GB', { timeZone: 'Asia/Kolkata', hour12: false });
    status.textContent = `(synced ${istTime} IST)`;
  }

  // Runs in lockstep with your site clock every second
  function tickFeedWithClock() {
    const now = new Date();
    const sec = now.getSeconds();
    const min = now.getMinutes();
    const remaining = 60 - sec;

    document.getElementById('feed-countdown').textContent = `· next sync in ${remaining}s`;

    // Trigger a fresh fetch right when the clock rolls over to :00
    if (sec === 0 && min !== lastSyncedMinute) {
      lastSyncedMinute = min;
      refreshAllFeeds();
    }
  }

  document.getElementById('refresh-feed').addEventListener('click', (e) => {
    e.preventDefault();
    refreshAllFeeds();
  });

  // Initial fetch on page load, then lock to the 1-second clock tick
  refreshAllFeeds();
  tickFeedWithClock();
  setInterval(tickFeedWithClock, 1000);
</script>
* Projects & Work
  * Reconfigurable Spatial Tensor Dataflow Engine *(Filed Patent)*
  * [Traffic Sign Recognition and AutoML](/projects/traffic-sign-recognition-automl/)
  * [AMBA APB / AXI4 UVM 1.2 & SVA Verification Suite](/projects/amba-apb-axi4-uvm-sva/)
  * LogEngine — High-Throughput C++17 Log Indexer
  * Fault-Tolerant Distributed Task Queue *(Python AsyncIO / gRPC)*
