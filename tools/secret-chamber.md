---
layout: default
title: Secret Chamber
permalink: /secret-chamber/
---

# Secret Chamber

<div id="cf-secret-tracker" style="font-family: monospace; border: 1px solid #444; padding: 16px; border-radius: 6px; margin: 20px 0;">
  <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 12px;">
    <strong>⚡ CODEFORCES CONTEST RADAR · 15-MIN ALARM + GCAL SYNC</strong>
    <div style="display: flex; gap: 8px;">
      <button onclick="enableBrowserAlerts()" style="font-family: monospace; cursor: pointer;">[enable desktop alerts]</button>
      <button onclick="triggerAlarm('Test Contest (15m Check)', 0)" style="font-family: monospace; cursor: pointer;">[test alarm]</button>
      <button onclick="loadCFContests()" style="font-family: monospace; cursor: pointer;">[refresh]</button>
    </div>
  </div>
  <div id="cf-status" style="font-size: 12px; opacity: 0.85; margin-bottom: 12px;">Syncing with Codeforces API...</div>
  <div id="cf-contest-list"></div>
</div>

<script>
const DEFAULT_REGISTERED = new Set([
  "ICPC 2026 Online Challenge 2 powered by Huawei",
  "Kotlin Heroes: Episode 15",
  "2026-2027 ICPC, NERC, Northern Eurasia Finals"
]);

let cachedContests = [];
const firedAlerts = new Set(JSON.parse(localStorage.getItem("cf_fired_alerts") || "[]"));

function getSavedRegistrations() {
  return new Set(JSON.parse(localStorage.getItem("cf_registered_ids") || "[]"));
}

function toggleRegistered(id) {
  const reg = getSavedRegistrations();
  if (reg.has(id)) reg.delete(id);
  else reg.add(id);
  localStorage.setItem("cf_registered_ids", JSON.stringify([...reg]));
  renderContests();
}

function enableBrowserAlerts() {
  if (!("Notification" in window)) {
    alert("This browser does not support desktop notifications.");
    return;
  }
  Notification.requestPermission().then(perm => {
    document.getElementById("cf-status").textContent =
      perm === "granted"
        ? "✅ Desktop notifications ENABLED. Keep this tab open for 15-min audio + popup alerts."
        : "⚠️ Notification permission blocked in Chrome site settings.";
  });
}

function playSynthBeep() {
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)();
    [0, 0.25, 0.5].forEach((offset, i) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = "sine";
      osc.frequency.value = i === 2 ? 880 : 660;
      gain.gain.setValueAtTime(0.25, ctx.currentTime + offset);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + offset + 0.2);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(ctx.currentTime + offset);
      osc.stop(ctx.currentTime + offset + 0.2);
    });
  } catch (e) {}
}

function triggerAlarm(name, id) {
  playSynthBeep();
  const msg = `15 minutes until ${name}! Open Codeforces room now.`;
  if ("Notification" in window && Notification.permission === "granted") {
    const n = new Notification("⚡ Codeforces Contest in 15 Mins!", {
      body: msg,
      requireInteraction: true
    });
    if (id) n.onclick = () => window.open(`https://codeforces.com/contests/${id}`, "_blank");
  } else {
    alert("⚡ " + msg);
  }
}

function formatGCalDate(unixSec) {
  return new Date(unixSec * 1000).toISOString().replace(/[-:]/g, "").split(".")[0] + "Z";
}

function download15MinICS(name, startSec, durationSec, id) {
  const dtStart = formatGCalDate(startSec);
  const dtEnd = formatGCalDate(startSec + durationSec);
  const dtStamp = formatGCalDate(Math.floor(Date.now() / 1000));
  const contestUrl = `https://codeforces.com/contests/${id}`;

  const icsContent = [
    "BEGIN:VCALENDAR",
    "VERSION:2.0",
    "PRODID:-//Soham Khadse//Secret Chamber CF Tracker//EN",
    "BEGIN:VEVENT",
    `UID:cf-${id}@khadsesoham.github.io`,
    `DTSTAMP:${dtStamp}`,
    `DTSTART:${dtStart}`,
    `DTEND:${dtEnd}`,
    `SUMMARY:[CF] ${name}`,
    `DESCRIPTION:Codeforces Contest Room: ${contestUrl}\\nReminder set 15 minutes before start.`,
    `URL:${contestUrl}`,
    "BEGIN:VALARM",
    "TRIGGER:-PT15M",
    "ACTION:DISPLAY",
    `DESCRIPTION:15 mins until ${name}!`,
    "END:VALARM",
    "END:VEVENT",
    "END:VCALENDAR"
  ].join("\r\n");

  const blob = new Blob([icsContent], { type: "text/calendar;charset=utf-8" });
  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = `cf-${id}-15min-reminder.ics`;
  link.click();
}

function getGoogleCalendarUrl(name, startSec, durationSec, id) {
  const dates = `${formatGCalDate(startSec)}/${formatGCalDate(startSec + durationSec)}`;
  const details = encodeURIComponent(`Codeforces Contest: https://codeforces.com/contests/${id}\n\nReminder: 15 minutes before start.`);
  return `https://calendar.google.com/calendar/render?action=TEMPLATE&text=${encodeURIComponent("[CF] " + name)}&dates=${dates}&details=${details}`;
}

function formatCountdown(sec) {
  if (sec <= 0) return "NOW";
  const d = Math.floor(sec / 86400);
  const h = Math.floor((sec % 86400) / 3600);
  const m = Math.floor((sec % 3600) / 60);
  return (d > 0 ? `${d}d ` : "") + `${h}h ${m}m`;
}

function renderContests() {
  const listEl = document.getElementById("cf-contest-list");
  const savedReg = getSavedRegistrations();
  const nowSec = Math.floor(Date.now() / 1000);
  listEl.innerHTML = "";

  cachedContests.forEach(c => {
    const isReg = savedReg.has(c.id) || [...DEFAULT_REGISTERED].some(r => c.name.includes(r));
    const secToStart = c.startTimeSeconds - nowSec;
    const secToAlert = (c.startTimeSeconds - 900) - nowSec;

    const startIST = new Date(c.startTimeSeconds * 1000).toLocaleString("en-IN", {
      timeZone: "Asia/Kolkata",
      weekday: "short", month: "short", day: "numeric",
      hour: "2-digit", minute: "2-digit"
    });
    const remIST = new Date((c.startTimeSeconds - 900) * 1000).toLocaleTimeString("en-IN", {
      timeZone: "Asia/Kolkata", hour: "2-digit", minute: "2-digit"
    });

    const badge = isReg
      ? `<span style="color: #22c55e; font-weight: bold;">[REGISTERED]</span>`
      : `<span style="color: #eab308;">[UPCOMING]</span>`;

    const row = document.createElement("div");
    row.style.cssText = "border-top: 1px dashed #444; padding: 10px 0; display: flex; flex-direction: column; gap: 6px;";
    row.innerHTML = `
      <div>${badge} <a href="https://codeforces.com/contests/${c.id}" target="_blank"><strong>${c.name}</strong></a></div>
      <div style="font-size: 12px;">
        Start: <strong>${startIST} IST</strong> (in ${formatCountdown(secToStart)}) · 15m Alert: <strong>${remIST} IST</strong> (${secToAlert > 0 ? "in " + formatCountdown(secToAlert) : "ALERT WINDOW"})
      </div>
      <div style="display: flex; gap: 12px; flex-wrap: wrap; font-size: 12px;">
        <a href="${getGoogleCalendarUrl(c.name, c.startTimeSeconds, c.durationSeconds, c.id)}" target="_blank">[+ Google Calendar]</a>
        <a href="javascript:void(0)" onclick='download15MinICS(${JSON.stringify(c.name)}, ${c.startTimeSeconds}, ${c.durationSeconds}, ${c.id})'>[↓ .ICS w/ 15m Alarm]</a>
        <a href="javascript:void(0)" onclick="toggleRegistered(${c.id})">[toggle registered]</a>
      </div>
    `;
    listEl.appendChild(row);
  });
}

function check15MinWindow() {
  const nowSec = Math.floor(Date.now() / 1000);
  const savedReg = getSavedRegistrations();

  cachedContests.forEach(c => {
    const isReg = savedReg.has(c.id) || [...DEFAULT_REGISTERED].some(r => c.name.includes(r));
    if (!isReg) return;

    const diff = c.startTimeSeconds - nowSec;
    // Trigger once when between 15m (900s) and 13m (780s) before start
    if (diff <= 900 && diff > 780 && !firedAlerts.has(c.id)) {
      firedAlerts.add(c.id);
      localStorage.setItem("cf_fired_alerts", JSON.stringify([...firedAlerts]));
      triggerAlarm(c.name, c.id);
    }
  });
  renderContests();
}

async function loadCFContests() {
  const statusEl = document.getElementById("cf-status");
  try {
    const res = await fetch("https://codeforces.com/api/contest.list?gym=false");
    const data = await res.json();
    if (data.status !== "OK") throw new Error("API error");

    cachedContests = data.result
      .filter(c => c.phase === "BEFORE")
      .sort((a, b) => a.startTimeSeconds - b.startTimeSeconds);

    const perm = ("Notification" in window) ? Notification.permission : "unsupported";
    statusEl.textContent = `Loaded ${cachedContests.length} upcoming contests · Handle: soham_khadse · Desktop Alerts: ${perm.toUpperCase()}`;
    renderContests();
  } catch (err) {
    statusEl.textContent = "Failed to fetch live Codeforces API. Check network or CORS.";
  }
}

loadCFContests();
setInterval(check15MinWindow, 10000);
</script>
