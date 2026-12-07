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
.versions-legend {
    display: grid;
    grid-template-columns: 1fr;
    gap: 0.65rem 1.5rem;
    margin: 0 0 2rem;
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
.versions-table-wrap { overflow-x: auto; margin-bottom: 2.5rem; }
.versions-table-wrap table {
    width: 100%;
    min-width: 46rem;
    border-collapse: collapse;
    margin: 0;
    font-size: 0.925rem;
}
.versions-table-wrap th {
    background: transparent;
    text-align: left;
    padding: 0.65rem 0.75rem;
    font-size: 0.68rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: #d6c4a8;
    border-bottom: 1px solid rgba(214, 196, 168, 0.35);
    white-space: nowrap;
}
.versions-table-wrap td {
    padding: 0.9rem 0.75rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    vertical-align: middle;
}
.versions-table-wrap tbody tr:last-child td { border-bottom: 0; }
.version-bold { font-weight: 700; }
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
        <th>Status</th>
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
        <td><span class="status-badge status-fut">FUT</span></td>
      </tr>
      <tr>
        <td class="version-bold">2.x</td>
        <td>October 1, 2025</td>
        <td>TBD</td>
        <td>TBD</td>
        <td>8.2, 8.3, 8.4</td>
        <td>Tailwind 4, Alpine.js 3</td>
        <td><span class="status-badge status-all">ALL</span></td>
      </tr>
      <tr>
        <td class="version-bold">1.x (LTS)</td>
        <td>March 14, 2023</td>
        <td>TBD</td>
        <td>TBD</td>
        <td>8.1, 8.2</td>
        <td>Tailwind 3, Alpine.js 3</td>
        <td><span class="status-badge status-all">ALL</span></td>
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
