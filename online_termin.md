---
layout: page
title: Termin 
permalink: termin
karenz_in_description: true
description: Termine und Kontakt zur Wahl-Physiotherapeutin Anna Jakob, BSc in Graz.
---

{% if site.data.karenz.active %}
<div class="karenz-notice">
  <h2>{{ site.data.karenz.title }}</h2>
  <p>{{ site.data.karenz.text }}</p>
  <p>{{ site.data.karenz.thanks }}</p>
  <p><a href="{{ '/#termin' | relative_url }}">Zu den Kontaktdaten</a></p>
</div>
{% else %}
<iframe title="Terminbuchungstool" width="100%" height="830px" style="overflow: auto; border: none; min-height: 830px;" src="https://app.synaptos.at/myapp/smartSchedule/scheduleOnlineBookingCore.jsf?jwt=eyJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJzeW5hcHRvcyIsImlhdCI6MTcwODMzOTIzNywiYXVkIjoiYWQxYzFkMzI4NDUyZjVkNTNlIn0.7M-ASRDyJorXYMy3fWcPq9IrVRkq3W64XwJ9-wFXH7W9w8dlWzPtGAfys91tvlDrp4o4LU_wqOz0_RZutkuOgw;"></iframe>
{% endif %}
