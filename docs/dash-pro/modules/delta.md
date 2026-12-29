---
title: Delta
layout: default
parent: Modules
grand_parent: Dash Pro
nav_order: 10
---

# Delta
Your live delta to your best lap of the session, or to the leader's: how much you're gaining or losing on this lap, as you drive it.

<div class="dp-grid">
  <figure><img src="{{ site.baseurl }}/images/dash-pro/modules/delta/module-140x134-delta.png" alt="Main" width="140" loading="lazy"><figcaption>Main</figcaption></figure>
  <figure><img src="{{ site.baseurl }}/images/dash-pro/modules/delta/module-140x134-delta-to-leader.png" alt="Delta to Leader" width="140" loading="lazy"><figcaption>Delta to Leader</figcaption></figure>
  <figure><img src="{{ site.baseurl }}/images/dash-pro/modules/delta/topbar-delta.png" alt="Topbar" width="758" loading="lazy"><figcaption>Topbar</figcaption></figure>
  <figure><img src="{{ site.baseurl }}/images/dash-pro/modules/delta/sidebar-delta.png" alt="Sidebar" width="28" loading="lazy"><figcaption>Sidebar</figcaption></figure>
</div>

* **Main and Data**: the delta in seconds, green while you're faster, yellow while you're slower, purple when you're also on pace to beat the session's best lap.
* **Topbar and Sidebar**: a bar that grows from the middle towards the faster or the slower side. The Topbar also shows the delta in the middle.

## Delta to Leader
The same delta, against P1's best lap instead of your own. When you're P1, it shows your normal delta.

P1 follows **Driver Positions** in the Lovely Plugin's timing options: the overall leader, or your class leader when positions are by class (**DELTA CLASS P1**). It shows 0.000 in grey until P1 has set a lap and your lap can be estimated.
