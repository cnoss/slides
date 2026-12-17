---
title: "Vorhang"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 4 (ca. 1 Minute)**

  Eine Kante wandert über das Bild: auf der einen Seite das Gemälde, auf der anderen das Verborgene. Bekannt aus Vorher-nachher-Slidern im Web.

  Gut mit Rasterung: jede Raste ein Stück weiter. Die Kante kann auch waagerecht laufen, dann passt sie besser zum Hochformat.

  Frage ans Publikum: Wie fühlt sich das an, wenn die Kante gerade über Josefs Gegenstand läuft?
---

{% statement "Vorhang", "Eine Kante wandert über das Bild. Auf der einen Seite das sichtbare Gemälde, auf der anderen das Verborgene." %}

{% frame '{"stage": "#ffffff", "bu": "Ausgangspunkt: Die Kante steht links im Bild.", "animate": false}' %}
<g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><defs><clipPath id="vh-a"><rect x="150" y="40" width="90.0" height="400"/></clipPath></defs><g clip-path="url(#vh-a)"><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="150" y="360.0" width="300" height="2" fill="#231f20"/>
<rect x="291.0" y="280.0" width="21.0" height="24.0" fill="#9313ce"/>
<circle cx="369.0" cy="188.0" r="18.0" fill="none" stroke="#9313ce" stroke-width="3"/>
</g></g><rect x="238.0" y="40" width="4" height="400" fill="#231f20"/>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="300.0" cy="511.0" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Drehen schiebt die Kante. Genau an der Kante sieht man, was sich verändert hat.", "animate": false}' %}
<g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><defs><clipPath id="vh-b"><rect x="150" y="40" width="174.0" height="400"/></clipPath></defs><g clip-path="url(#vh-b)"><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="150" y="360.0" width="300" height="2" fill="#231f20"/>
<rect x="291.0" y="280.0" width="21.0" height="24.0" fill="#9313ce"/>
<circle cx="369.0" cy="188.0" r="18.0" fill="none" stroke="#9313ce" stroke-width="3"/>
</g></g><rect x="322.0" y="40" width="4" height="400" fill="#231f20"/>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="316.5" cy="539.5" r="5" fill="#ffffff"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Vorhang: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Präziser Vergleich an genau einer Stelle.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Lernt man in Sekunden, das Muster ist bekannt.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Passt gut zu einer Rasterung des Reglers.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Bekanntes Web-Muster, wenig überraschend.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Änderungen abseits der Kante bemerkt man nicht.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Bei Hochformat und zwei Screens wird der Weg lang.</p>' %}
  </div>
</section>
