---
layout: project
title: MAE3270 Torque Wrench Design
order: 6
description: Mechanical design project featuring a torque wrench
technologies: [Fusion 360, Ansys, GrantaEDU, MATLAB]
image: /assets/images/materialspic.png
imagealt: Materials and components used in the MAE3270 torque wrench design project
file: /assets/content/MAE3270finalHW.pdf
permalink: /mae3270-torque-wrench-design/
---

<p>This project presents the MAE3270 torque wrench design.</p>

{% assign report = site.static_files | where: "path", page.file | first %}
{% if report %}
<p><a href="{{ page.file | relative_url }}" target="_blank" rel="noopener noreferrer" class="btn btn-primary">Download Full Report</a></p>

<iframe
  src="{{ page.file | relative_url }}#view=FitH"
  title="MAE3270 Torque Wrench Design report"
  width="100%"
  height="800"
  loading="lazy"
  style="border: none;">
</iframe>
{% else %}
<p>The full PDF report will be available here soon.</p>
{% endif %}
