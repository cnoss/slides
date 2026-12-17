---
title: "Blinkvergleich"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 7 (ca. 1 Minute)**

  Zwei Aufnahmen wechseln sich ab, was sich unterscheidet, springt. Vorbild ist der Blinkkomparator aus der Astronomie, mit dem Clyde Tombaugh 1930 den Pluto gefunden hat: Zwei Fotos des Sternenhimmels im Wechsel, was sich bewegt, fällt auf.

  Der Regler steuert das Tempo. Achtung Barrierefreiheit: höchstens drei Wechsel pro Sekunde (WCAG 2.3.1, Grenzwert für Blitze).

  Die Animation in der Skizze steht still, wenn »Bewegung reduzieren« aktiv ist.
---

{% statement "Blinkvergleich", "Zwei Aufnahmen wechseln schnell hin und her, Änderungen springen ins Auge. Die Drehgeschwindigkeit bestimmt den Takt." %}

{% frame '{"stage": "#ffffff", "bu": "Langsam gedreht: ruhiger Takt.", "animate": false}' %}
<style>
@keyframes bl-a{0%,49.9%{opacity:0}50%,100%{opacity:1}}
.bl-a{animation:bl-a 2.4s linear infinite}
@media (prefers-reduced-motion: reduce){.bl-a{animation:none;opacity:.5}}
</style><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><g class="bl-a"><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="150" y="360.0" width="300" height="2" fill="#231f20"/>
<rect x="291.0" y="280.0" width="21.0" height="24.0" fill="#9313ce"/>
<circle cx="369.0" cy="188.0" r="18.0" fill="none" stroke="#9313ce" stroke-width="3"/>
</g></g>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="312.2" cy="515.4" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Schneller gedreht: schnellerer Takt.", "animate": false}' %}
<style>
@keyframes bl-b{0%,49.9%{opacity:0}50%,100%{opacity:1}}
.bl-b{animation:bl-b 1.2s linear infinite}
@media (prefers-reduced-motion: reduce){.bl-b{animation:none;opacity:.5}}
</style><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><g class="bl-b"><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="150" y="360.0" width="300" height="2" fill="#231f20"/>
<rect x="291.0" y="280.0" width="21.0" height="24.0" fill="#9313ce"/>
<circle cx="369.0" cy="188.0" r="18.0" fill="none" stroke="#9313ce" stroke-width="3"/>
</g></g>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="312.2" cy="544.6" r="5" fill="#ffffff"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Blinkvergleich: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Das Auge erkennt Unterschiede in Bewegung schneller als nebeneinander.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Bewährte Methode mit guter Geschichte.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Der Regler steuert etwas Spürbares: das Tempo.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Flackern ist anstrengend und für manche Menschen gefährlich. Höchstens drei Wechsel pro Sekunde.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Funktioniert nur bei deckungsgleichen Aufnahmen, also bei den Referenzwerken.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Zeigt den Unterschied, erklärt ihn aber nicht.</p>' %}
  </div>
</section>
