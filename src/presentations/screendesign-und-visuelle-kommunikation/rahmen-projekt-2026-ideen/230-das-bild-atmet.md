---
title: "Das Bild atmet"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 16 (ca. 1 Minute)**

  Im Ruhezustand blendet das Gemälde langsam ins Infrarot und zurück. Aus der Entfernung sieht man: Hier gibt es ein Bild unter dem Bild.

  Die Skizze läuft als Animation, acht Sekunden pro Atemzug. Frage ans Publikum: Merkt man daran, dass man selbst eingreifen kann? Vermutlich nicht. Was müsste dazukommen?

  Leitplanken 6 und 8: Schon der Ruhezustand verrät, worum es geht. Der Ruhezustand ist lebendig.
---

{% statement "Das Bild atmet", "Im Ruhezustand blendet das Gemälde langsam zwischen den Aufnahmen und deutet das Verborgene an." %}

{% frame '{"stage": "#ffffff", "bu": "Ein Atemzug dauert hier acht Sekunden. Niemand ist am Regler.", "animate": false}' %}
<style>
@keyframes ba-atmen{0%,15%{opacity:0}50%,65%{opacity:1}100%{opacity:0}}
.ba-atmen{animation:ba-atmen 8s ease-in-out infinite}
@media (prefers-reduced-motion: reduce){.ba-atmen{animation:none;opacity:.5}}
</style><g opacity="1.0">
<rect x="150" y="40" width="300" height="400" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="405.0" cy="112.0" r="30.0" fill="#888888"/>
<circle cx="249.0" cy="160.0" r="21.0" fill="#888888"/>
<rect x="216.0" y="192.0" width="66.0" height="168.0" fill="#888888"/>
<circle cx="354.0" cy="208.0" r="18.0" fill="#888888"/>
<rect x="324.0" y="236.0" width="60.0" height="124.0" fill="#888888"/>
<rect x="150" y="360.0" width="300" height="2" fill="#888888"/>
</g><g class="ba-atmen"><g opacity="1.0">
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
<circle cx="300" cy="511" r="5" fill="#888888"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Das Bild atmet: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Zeigt schon aus der Entfernung, worum es geht.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Ruhig, passt ins Museum.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Lädt ein, ohne Text.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Zu langsam: niemand bemerkt es. Zu schnell: unruhig.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Zeigt das Verborgene, aber nicht, dass man selbst eingreifen kann.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Kann wie ein Bildschirmschoner wirken.</p>' %}
  </div>
</section>
