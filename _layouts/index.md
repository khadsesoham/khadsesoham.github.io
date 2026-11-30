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
* Projects & Work
  * Reconfigurable Spatial Tensor Dataflow Engine *(Filed Patent)*
  * [Traffic Sign Recognition and AutoML](/projects/traffic-sign-recognition-automl/)
  * [AMBA APB / AXI4 UVM 1.2 & SVA Verification Suite](/projects/amba-apb-axi4-uvm-sva/)
  * LogEngine — High-Throughput C++17 Log Indexer
  * Fault-Tolerant Distributed Task Queue *(Python AsyncIO / gRPC)*
