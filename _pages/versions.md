---
title: HydePHP Versions
description: Release dates and timelines for security and bug fixes for all versions of HydePHP.
navigation.hidden: true
---

<style>
.status-badge {
    display: inline-block;
    padding: 0.2rem 0.45rem;
    border-radius: 0.3rem;
    font-weight: 600;
    font-size: 0.7rem;
    letter-spacing: 0.04em;
    line-height: 1.2;
    text-transform: uppercase;
    color: #fff;
}
.status-all { background-color: #059669; }
.status-sec { background-color: #d97706; }
.status-eol { background-color: #dc2626; }
.status-fut { background-color: #4f46e5; }
#page-body .versions-legend {
    display: grid;
    grid-template-columns: 1fr;
    gap: 0.75rem 2rem;
    margin: 1.6rem 0 2.25rem;
}
@media (min-width: 640px) {
    .versions-legend { grid-template-columns: 1fr 1fr; }
}
.versions-legend-item {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    white-space: nowrap;
}
#page-body .versions-table-wrap { margin-top: 1.35rem; margin-bottom: 0.5rem; }
#page-body .versions-table-wrap table {
    width: 100%;
    min-width: 0;
    margin: 0;
    border-collapse: collapse;
}
#page-body .versions-table-wrap th,
#page-body .versions-table-wrap td {
    padding-right: 14px;
    padding-left: 14px;
    border-right: 1px solid var(--line);
}
#page-body .versions-table-wrap th:first-child,
#page-body .versions-table-wrap td:first-child { padding-left: 0; }
#page-body .versions-table-wrap th:last-child,
#page-body .versions-table-wrap td:last-child { padding-right: 0; border-right: 0; }
.version-bold { font-weight: 700; }
#page-body .versions-table-wrap .version-status-row td {
    padding-top: 0;
    padding-bottom: 0.75rem;
    border-right: 0;
    font-size: 0.8rem;
}
.version-status-label {
    margin-right: 0.5rem;
    color: var(--gold);
    font-size: 0.68rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    text-transform: uppercase;
}
</style>

## Status

<div class="versions-legend">
    <div class="versions-legend-item">
        <span class="status-badge status-all">ALL</span>
        <span>Bug & security fixes</span>
    </div>
    <div class="versions-legend-item">
        <span class="status-badge status-sec">SEC</span>
        <span>Security fixes only</span>
    </div>
    <div class="versions-legend-item">
        <span class="status-badge status-eol">EOL</span>
        <span>End of Life</span>
    </div>
    <div class="versions-legend-item">
        <span class="status-badge status-fut">FUT</span>
        <span>Future release</span>
    </div>
</div>

## Currently supported versions

<div class="versions-table-wrap">
  <table>
    <thead>
      <tr>
        <th>Version</th>
        <th>Release date</th>
        <th>Bug Fixes Until</th>
        <th>Security Fixes Until</th>
        <th>PHP Versions</th>
        <th>JS Framework</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="version-bold">3.x</td>
        <td>Autumn 2026 (Expected)</td>
        <td>TBD</td>
        <td>TBD</td>
        <td>8.3, 8.4, 8.5</td>
        <td>Tailwind 4, Alpine.js 3</td>
      </tr>
      <tr class="version-status-row">
        <td colspan="6"><span class="version-status-label">Status</span><span class="status-badge status-fut">FUT</span></td>
      </tr>
      <tr>
        <td class="version-bold">2.x</td>
        <td>October 1, 2025</td>
        <td>TBD</td>
        <td>TBD</td>
        <td>8.2, 8.3, 8.4</td>
        <td>Tailwind 4, Alpine.js 3</td>
      </tr>
      <tr class="version-status-row">
        <td colspan="6"><span class="version-status-label">Status</span><span class="status-badge status-all">ALL</span></td>
      </tr>
      <tr>
        <td class="version-bold">1.x (LTS)</td>
        <td>March 14, 2023</td>
        <td>TBD</td>
        <td>TBD</td>
        <td>8.1, 8.2</td>
        <td>Tailwind 3, Alpine.js 3</td>
      </tr>
      <tr class="version-status-row">
        <td colspan="6"><span class="version-status-label">Status</span><span class="status-badge status-all">ALL</span></td>
      </tr>
    </tbody>
  </table>
</div>

## Framework Dependencies

<div class="versions-table-wrap">
  <table>
    <thead>
      <tr>
        <th>HydePHP Version</th>
        <th>Laravel Version</th>
        <th>Tailwind Version</th>
        <th>Alpine.js Version</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="version-bold">3.x</td>
        <td>Laravel 13</td>
        <td>Tailwind 4</td>
        <td>Alpine.js 3</td>
      </tr>
      <tr>
        <td class="version-bold">2.x</td>
        <td>Laravel 11</td>
        <td>Tailwind 4</td>
        <td>Alpine.js 3</td>
      </tr>
      <tr>
        <td class="version-bold">1.x</td>
        <td>Laravel 10</td>
        <td>Tailwind 3</td>
        <td>Alpine.js 3</td>
      </tr>
    </tbody>
  </table>
</div>

## Hyde Package Matrix

<div class="versions-table-wrap">
  <table>
    <thead>
      <tr>
        <th>HydePHP Version</th>
        <th><a href="https://github.com/hydephp/realtime-compiler">Realtime Compiler</a></th>
        <th><a href="https://github.com/hydephp/hydefront">HydeFront</a></th>
        <th><a href="https://github.com/hydephp/hydesearch">HydeSearch</a></th>
        <th><a href="https://github.com/hydephp/vite-plugin">Vite Plugin</a></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="version-bold">3.x</td>
        <td>TBD</td>
        <td>TBD</td>
        <td>Not used</td>
        <td>TBD</td>
      </tr>
      <tr>
        <td class="version-bold">2.x</td>
        <td>4.x</td>
        <td>4.x</td>
        <td>Not used</td>
        <td>1.x</td>
      </tr>
      <tr>
        <td class="version-bold">1.x (LTS)</td>
        <td>3.x (LTS)</td>
        <td>3.x (LTS)</td>
        <td>0.x</td>
        <td>Not used</td>
      </tr>
    </tbody>
  </table>
</div>
