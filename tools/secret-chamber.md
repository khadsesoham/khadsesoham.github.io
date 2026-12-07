---
layout: default
title: Secret Chamber
permalink: /secret-chamber/
---

# Secret Chamber

<div id="cf-secret-tracker" style="font-family: monospace; border: 1px solid #444; padding: 16px; border-radius: 6px; margin: 20px 0;">
  <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px;">
    <strong>⚡ CODEFORCES CONTEST RADAR · 15-MIN GOOGLE CALENDAR SYNC</strong>
    <button onclick="loadCFContests()" style="font-family: monospace; cursor: pointer;">[refresh api]</button>
  </div>
  <div id="cf-status" style="font-size: 12px; opacity: 0.8; margin-bottom: 12px;">Syncing with Codeforces API...</div>
  <div id="cf-contest-list"></div>
</div>

<script>
// Pre-seeded with your confirmed registered contests from Codeforces
const DEFAULT_REGISTERED = new Set([
  "ICPC 2026 Online Challenge 2 powered by Huawei",
  "Kotlin Heroes: Episode 15",
  "2026-2027 ICPC, NERC, Northern Eurasia Finals"
]);

function getSavedRegistrations() {
  const saved = JSON.parse(localStorage.getItem("cf_registered_ids") || "[]");
  return new Set(saved);
}

function toggleRegistered(id) {
  const reg = getSavedRegistrations();
  if (reg.has(id)) reg.delete(id);
  else reg.add(id);
  localStorage.setItem("cf_registered_ids", JSON.stringify([...reg]));
  loadCFContests();
}

function formatGCalDate(unixSec) {
  const d = new Date(unixSec * 1000);
  return d.toISOString().replace(/[-:]/g, "").split(".")[0] + "Z";
}

// Downloads an .ics file with a strict 15-minute VALARM reminder for Google Calendar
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
  const details = encodeURIComponent(`Codeforces Contest: https://codeforces.com/contests/${id}\n\nNote: Ensure 15-min notification is active.`);
  return `https://calendar.google.com/calendar/render?action=TEMPLATE&text=${encodeURIComponent("[CF] " + name)}&dates=${dates}&details=${details}`;
}

async function loadCFContests() {
  const listEl = document.getElementById("cf-contest-list");
  const statusEl = document.getElementById("cf-status");
  const savedReg = getSavedRegistrations();

  try {
    const res = await fetch("https://codeforces.com/api/contest.list?gym=false");
    const data = await res.json();
    if (data.status !== "OK") throw new Error("API error");

    const upcoming = data.result
      .filter(c => c.phase === "BEFORE")
      .sort((a, b) => a.startTimeSeconds - b.startTimeSeconds);

    statusEl.textContent = `Loaded ${upcoming.length} upcoming contests · Handle: soham_khadse`;
    listEl.innerHTML = "";

    upcoming.forEach(c => {
      const isReg = savedReg.has(c.id) || [...DEFAULT_REGISTERED].some(r => c.name.includes(r));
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
        <div>${badge} <strong>${c.name}</strong></div>
        <div style="font-size: 12px;">
          Start: <strong>${startIST} IST</strong> · 15m Alert: <strong>${remIST} IST</strong>
        </div>
        <div style="display: flex; gap: 12px; flex-wrap: wrap; font-size: 12px;">
          <a href="${getGoogleCalendarUrl(c.name, c.startTimeSeconds, c.durationSeconds, c.id)}" target="_blank">[+ Google Calendar]</a>
          <a href="javascript:void(0)" onclick='download15MinICS(${JSON.stringify(c.name)}, ${c.startTimeSeconds}, ${c.durationSeconds}, ${c.id})'>[↓ .ICS w/ 15m Alarm]</a>
          <a href="javascript:void(0)" onclick="toggleRegistered(${c.id})">[toggle registered]</a>
        </div>
      `;
      listEl.appendChild(row);
    });
  } catch (err) {
    statusEl.textContent = "Failed to fetch live Codeforces API. Check network or CORS.";
  }
}

loadCFContests();
</script>
