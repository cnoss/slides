---
title: "Geführte Tour"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 9 (ca. 1 Minute)**

  Die Fundstellen liegen als Stationen auf einer Route. Eine Raste weiter, und das Bild fährt zur nächsten Station und zeigt sie in der passenden Aufnahmeart. Zu jeder Station gehört die Kurzfassung des Textes.

  Frage ans Publikum: Was passiert nach der letzten Station? Und wer nach zehn Sekunden geht, hat nur die erste gesehen.
---

{% statement "Geführte Tour", "Der Regler springt von Fundstelle zu Fundstelle, das Bild fährt jeweils dorthin." %}

{% frame '{"stage": "#ffffff", "bu": "Die Fundstellen liegen als Stationen auf einer Route.", "animate": false}' %}
<g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><polyline points="301.5,292.0 369.0,188.0 249.0,160.0" fill="none" stroke="#9313ce" stroke-width="3" stroke-dasharray="8 6"/><circle cx="301.5" cy="292.0" r="12" fill="#9313ce"/><circle cx="369.0" cy="188.0" r="10" fill="#9313ce"/><circle cx="249.0" cy="160.0" r="8" fill="#9313ce"/>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="300.0" cy="511.0" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Eine Raste weiter: Das Bild fährt zur ersten Station und zeigt sie im Infrarot.", "animate": false}' %}
<defs><clipPath id="gt-b"><rect x="150" y="40" width="300" height="400"/></clipPath></defs><g clip-path="url(#gt-b)"><g opacity="1.0">
<rect x="12.4" y="-228.9" width="570.0" height="760.0" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="496.9" cy="-92.1" r="57.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="200.5" cy="-0.9" r="39.9" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="137.8" y="59.9" width="125.4" height="319.2" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="400.0" cy="90.3" r="34.2" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="343.0" y="143.5" width="114.0" height="235.6" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="12.4" y="379.1" width="570.0" height="2" fill="#231f20"/>
<rect x="280.3" y="227.1" width="39.9" height="45.6" fill="#9313ce"/>
<circle cx="428.5" cy="52.3" r="34.2" fill="none" stroke="#9313ce" stroke-width="3"/>
</g></g><rect x="150" y="40" width="300" height="400" fill="none" stroke="#888888" stroke-width="2"/>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="313.4" cy="516.6" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Nächste Raste: zur zweiten Station.", "animate": false}' %}
<defs><clipPath id="gt-c"><rect x="150" y="40" width="300" height="400"/></clipPath></defs><g clip-path="url(#gt-c)"><g opacity="1.0">
<rect x="-103.0" y="-51.1" width="570.0" height="760.0" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="381.5" cy="85.7" r="57.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="85.1" cy="176.9" r="39.9" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="22.4" y="237.7" width="125.4" height="319.2" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="284.6" cy="268.1" r="34.2" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="227.6" y="321.3" width="114.0" height="235.6" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="-103.0" y="556.9" width="570.0" height="2" fill="#231f20"/>
<rect x="164.9" y="404.9" width="39.9" height="45.6" fill="#9313ce"/>
<circle cx="313.1" cy="230.1" r="34.2" fill="none" stroke="#9313ce" stroke-width="3"/>
</g></g><rect x="150" y="40" width="300" height="400" fill="none" stroke="#888888" stroke-width="2"/>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="319.0" cy="530.0" r="5" fill="#ffffff"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Geführte Tour: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Passt genau zur Rasterung: eine Raste, eine Station.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Niemand verirrt sich.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Texte lassen sich den Stationen genau zuordnen.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Wenig Freiheit, eher Diashow als Entdeckung.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Wer nur kurz bleibt, sieht nur die erste Station.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Die Reihenfolge ist eine redaktionelle Entscheidung.</p>' %}
  </div>
</section>
