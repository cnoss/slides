---
title: Herkunft
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Input (ca. 3 Minuten)**

  - Customer Journey Map, schrittweise: oben die Phasen, darunter, was die Person tut und denkt, unten die Gefühlskurve. Blickwinkel der Person, Zeit läuft von links nach rechts.
  - Service Blueprint (Shostack 1984), schrittweise: oben die Handlungen der Person, darunter, was sie vom Dienst sieht (Frontstage), unter der Sichtbarkeitslinie, was im Hintergrund passiert (Backstage), ganz unten unterstützende Prozesse.
  - Ablaufkarten nehmen Phasen und Erleben von der Journey Map, die Zeilen für Person und System vom Blueprint. Den Backstage-Teil brauchen wir nicht, wir gestalten das, was man sieht.

  **Kernaussage:** Ablaufkarten modellieren, wie sich das ganze System verhält, aus Sicht der Menschen davor.
---

{% interlude "Woher das kommt", "Journey Map und Service Blueprint" %}

{% frame '{"stage":"#ffffff", "w":900, "h":500, "bu":"Customer Journey Map: Phasen von links nach rechts"}' %}
<rect data-id="jm-ph0" x="90" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph1" x="280" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph2" x="470" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph3" x="660" y="40" width="170" height="14" fill="#888888" />
{% endframe %}

{% frame '{"stage":"#ffffff", "w":900, "h":500, "bu":"Pro Phase: Was tut die Person, was denkt sie?"}' %}
<rect data-id="jm-ph0" x="90" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph1" x="280" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph2" x="470" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph3" x="660" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-a0" x="90" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t0" x="90" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u0" x="90" y="172" width="100" height="12" fill="#e4e4e4" />
<rect data-id="jm-a1" x="280" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t1" x="280" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u1" x="280" y="172" width="100" height="12" fill="#e4e4e4" />
<rect data-id="jm-a2" x="470" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t2" x="470" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u2" x="470" y="172" width="100" height="12" fill="#e4e4e4" />
<rect data-id="jm-a3" x="660" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t3" x="660" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u3" x="660" y="172" width="100" height="12" fill="#e4e4e4" />
{% endframe %}

{% frame '{"stage":"#ffffff", "w":900, "h":500, "bu":"Und wie geht es ihr dabei? Die Gefühlskurve zeigt, wo es hakt."}' %}
<rect data-id="jm-ph0" x="90" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph1" x="280" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph2" x="470" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-ph3" x="660" y="40" width="170" height="14" fill="#888888" />
<rect data-id="jm-a0" x="90" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t0" x="90" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u0" x="90" y="172" width="100" height="12" fill="#e4e4e4" />
<rect data-id="jm-a1" x="280" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t1" x="280" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u1" x="280" y="172" width="100" height="12" fill="#e4e4e4" />
<rect data-id="jm-a2" x="470" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t2" x="470" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u2" x="470" y="172" width="100" height="12" fill="#e4e4e4" />
<rect data-id="jm-a3" x="660" y="80" width="170" height="56" rx="4" fill="#d9d9d9" />
<rect data-id="jm-t3" x="660" y="152" width="130" height="12" fill="#e4e4e4" />
<rect data-id="jm-u3" x="660" y="172" width="100" height="12" fill="#e4e4e4" />
<line data-id="jm-base" x1="90" y1="340" x2="830" y2="340" stroke="#d9d9d9" stroke-width="2" stroke-dasharray="8 8" />
<polyline data-id="jm-curve" points="175,280 365,370 555,420 745,270" fill="none" stroke="#9313ce" stroke-width="5" stroke-linejoin="round" />
<circle data-id="jm-p0" cx="175" cy="280" r="10" fill="#9313ce" />
<circle data-id="jm-p1" cx="365" cy="370" r="10" fill="#9313ce" />
<circle data-id="jm-p2" cx="555" cy="420" r="10" fill="#9313ce" />
<circle data-id="jm-p3" cx="745" cy="270" r="10" fill="#9313ce" />
{% endframe %}

{% frame '{"stage":"#ffffff", "w":900, "h":500, "bu":"Service Blueprint: oben die Person, darunter, was sie vom Dienst sieht. Lila: die Sichtbarkeitslinie, darunter liegt der Hintergrund."}' %}
<rect data-id="bp-p0" x="90" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v0" x1="155.0" y1="100" x2="155.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f0" x="90" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b0" x="90" y="290" width="130" height="50" rx="4" fill="#c4c4c4" />
<rect data-id="bp-s0" x="90" y="400" width="130" height="40" rx="4" fill="#e4e4e4" />
<rect data-id="bp-p1" x="250" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v1" x1="315.0" y1="100" x2="315.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f1" x="250" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b1" x="250" y="290" width="130" height="50" rx="4" fill="#c4c4c4" />
<rect data-id="bp-s1" x="250" y="400" width="130" height="40" rx="4" fill="#e4e4e4" />
<rect data-id="bp-p2" x="410" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v2" x1="475.0" y1="100" x2="475.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f2" x="410" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b2" x="410" y="290" width="130" height="50" rx="4" fill="#c4c4c4" />
<rect data-id="bp-s2" x="410" y="400" width="130" height="40" rx="4" fill="#e4e4e4" />
<rect data-id="bp-p3" x="570" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v3" x1="635.0" y1="100" x2="635.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f3" x="570" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b3" x="570" y="290" width="130" height="50" rx="4" fill="#c4c4c4" />
<rect data-id="bp-s3" x="570" y="400" width="130" height="40" rx="4" fill="#e4e4e4" />
<rect data-id="bp-p4" x="730" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v4" x1="795.0" y1="100" x2="795.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f4" x="730" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b4" x="730" y="290" width="130" height="50" rx="4" fill="#c4c4c4" />
<rect data-id="bp-s4" x="730" y="400" width="130" height="40" rx="4" fill="#e4e4e4" />
<line data-id="bp-l1" x1="60" y1="130" x2="890" y2="130" stroke="#888888" stroke-width="2" stroke-dasharray="6 6" />
<line data-id="bp-l2" x1="60" y1="255" x2="890" y2="255" stroke="#9313ce" stroke-width="3" stroke-dasharray="10 6" />
<line data-id="bp-l3" x1="60" y1="370" x2="890" y2="370" stroke="#888888" stroke-width="2" stroke-dasharray="6 6" />
{% endframe %}

{% frame '{"stage":"#ffffff", "w":900, "h":500, "bu":"Ablaufkarten brauchen nur, was oberhalb der Sichtbarkeitslinie liegt: die Person und das, was das System zeigt."}' %}
<rect data-id="bp-p0" x="90" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v0" x1="155.0" y1="100" x2="155.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f0" x="90" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b0" x="90" y="290" width="130" height="50" rx="4" fill="#c4c4c4" opacity="0.15" />
<rect data-id="bp-s0" x="90" y="400" width="130" height="40" rx="4" fill="#e4e4e4" opacity="0.15" />
<rect data-id="bp-p1" x="250" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v1" x1="315.0" y1="100" x2="315.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f1" x="250" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b1" x="250" y="290" width="130" height="50" rx="4" fill="#c4c4c4" opacity="0.15" />
<rect data-id="bp-s1" x="250" y="400" width="130" height="40" rx="4" fill="#e4e4e4" opacity="0.15" />
<rect data-id="bp-p2" x="410" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v2" x1="475.0" y1="100" x2="475.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f2" x="410" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b2" x="410" y="290" width="130" height="50" rx="4" fill="#c4c4c4" opacity="0.15" />
<rect data-id="bp-s2" x="410" y="400" width="130" height="40" rx="4" fill="#e4e4e4" opacity="0.15" />
<rect data-id="bp-p3" x="570" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v3" x1="635.0" y1="100" x2="635.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f3" x="570" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b3" x="570" y="290" width="130" height="50" rx="4" fill="#c4c4c4" opacity="0.15" />
<rect data-id="bp-s3" x="570" y="400" width="130" height="40" rx="4" fill="#e4e4e4" opacity="0.15" />
<rect data-id="bp-p4" x="730" y="40" width="130" height="60" rx="4" fill="#d9d9d9" />
<line data-id="bp-v4" x1="795.0" y1="100" x2="795.0" y2="160" stroke="#888888" stroke-width="2" />
<rect data-id="bp-f4" x="730" y="160" width="130" height="60" rx="4" fill="#ffffff" stroke="#231f20" stroke-width="2" />
<rect data-id="bp-b4" x="730" y="290" width="130" height="50" rx="4" fill="#c4c4c4" opacity="0.15" />
<rect data-id="bp-s4" x="730" y="400" width="130" height="40" rx="4" fill="#e4e4e4" opacity="0.15" />
<line data-id="bp-l1" x1="60" y1="130" x2="890" y2="130" stroke="#888888" stroke-width="2" stroke-dasharray="6 6" />
<line data-id="bp-l2" x1="60" y1="255" x2="890" y2="255" stroke="#9313ce" stroke-width="3" stroke-dasharray="10 6" />
<line data-id="bp-l3" x1="60" y1="370" x2="890" y2="370" stroke="#888888" stroke-width="2" stroke-dasharray="6 6" opacity="0.15" />
{% endframe %}

{% statement "Ablaufkarten nehmen von beiden etwas.", "Die Phasen und das Erleben von der Journey Map. Die Zeilen für Person und System vom Blueprint." %}
