---
title: "Überblenden"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 2 (ca. 1 Minute)**

  Die einfachste Idee: eine Achse, eine Bedeutung. Linksanschlag ist das Gemälde, Rechtsanschlag die Unterzeichnung, dazwischen stufenlos.

  Gut kombinierbar mit Rücksprung zur Mitte (Reglerkarte): Loslassen, und das Gemälde ist wieder da. Dann wäre die Mitte das Gemälde, links Röntgen, rechts Infrarot.

  Frage ans Publikum: Findet man so die kleine Änderung an Marias Gesicht?
---

{% statement "Überblenden", "Die Drehung blendet stufenlos von der sichtbaren Aufnahme in eine andere Aufnahmeart." %}

{% frame '{"stage": "#ffffff", "bu": "Ausgangspunkt: das Gemälde, wie man es im Museum sieht.", "animate": false}' %}
<g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="300.0" cy="511.0" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Halbe Drehung: Beide Aufnahmen liegen übereinander.", "animate": false}' %}
<g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><g opacity="0.5">
<rect x="150" y="40" width="300" height="400" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="150" y="360.0" width="300" height="2" fill="#231f20"/>
<rect x="291.0" y="280.0" width="21.0" height="24.0" fill="#9313ce"/>
<circle cx="369.0" cy="188.0" r="18.0" fill="none" stroke="#9313ce" stroke-width="3"/>
</g>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="319.0" cy="530.0" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Ganze Drehung: nur noch die Unterzeichnung.", "animate": false}' %}
<g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="150" y="360.0" width="300" height="2" fill="#231f20"/>
<rect x="291.0" y="280.0" width="21.0" height="24.0" fill="#9313ce"/>
<circle cx="369.0" cy="188.0" r="18.0" fill="none" stroke="#9313ce" stroke-width="3"/>
</g>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="300.0" cy="549.0" r="5" fill="#ffffff"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Überblenden: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Eine Achse, eine Bedeutung. Passt genau zum Drehen.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Das ganze Bild bleibt im Blick.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Mit Rücksprung zur Mitte: loslassen, und das Gemälde ist wieder da.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Kleine Änderungen gehen im Ganzen unter.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Bei drei Aufnahmearten wird die Reihenfolge willkürlich.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Schnell verstanden, schnell erschöpft.</p>' %}
  </div>
</section>
