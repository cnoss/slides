---
title: "Zwei Fenster"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 5 (ca. 1 Minute)**

  Die zwei Screens als Paar: links das Gemälde, wie man es im Museum sieht, rechts dasselbe Bild in einer anderen Aufnahmeart. Der Regler wechselt die Aufnahmeart.

  Ist vermutlich das, was die meisten zuerst denken. Gut als Referenz, gegen die man die anderen Ideen hält.

  Frage ans Publikum: Wo schauen die Zuschauenden hin?
---

{% statement "Zwei Fenster", "Ein Screen zeigt das Gemälde, wie man es im Museum sieht, der andere dasselbe Bild in einer anderen Aufnahmeart. Der Regler wechselt die Aufnahmeart." %}

{% frame '{"stage": "#ffffff", "bu": "Ausgangspunkt: rechts das Infrarot.", "animate": false, "w": 900, "h": 500}' %}
<rect x="245" y="20" width="200" height="356" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<rect x="455" y="20" width="200" height="356" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<g opacity="1.0">
<rect x="255" y="78.0" width="180" height="240" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="408.0" cy="121.2" r="18.0" fill="#888888"/>
<circle cx="314.4" cy="150.0" r="12.6" fill="#888888"/>
<rect x="294.6" y="169.2" width="39.6" height="100.8" fill="#888888"/>
<circle cx="377.4" cy="178.8" r="10.8" fill="#888888"/>
<rect x="359.4" y="195.6" width="36.0" height="74.4" fill="#888888"/>
<rect x="255" y="270.0" width="180" height="2" fill="#888888"/>
</g><g opacity="1.0">
<rect x="465" y="78.0" width="180" height="240" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<circle cx="618.0" cy="121.2" r="18.0" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="524.4" cy="150.0" r="12.6" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="504.6" y="169.2" width="39.6" height="100.8" fill="none" stroke="#231f20" stroke-width="2"/>
<circle cx="587.4" cy="178.8" r="10.8" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="569.4" y="195.6" width="36.0" height="74.4" fill="none" stroke="#231f20" stroke-width="2"/>
<rect x="465" y="270.0" width="180" height="2" fill="#231f20"/>
<rect x="549.6" y="222.0" width="12.6" height="14.4" fill="#9313ce"/>
<circle cx="596.4" cy="166.8" r="10.8" fill="none" stroke="#9313ce" stroke-width="3"/>
</g>
<circle cx="450" cy="440" r="30" fill="#231f20"/>
<circle cx="450.0" cy="421.0" r="5" fill="#ffffff"/>
{% endframe %}
{% frame '{"stage": "#ffffff", "bu": "Weiterdrehen: rechts jetzt das Röntgenbild.", "animate": false, "w": 900, "h": 500}' %}
<rect x="245" y="20" width="200" height="356" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<rect x="455" y="20" width="200" height="356" fill="#ffffff" stroke="#888888" stroke-width="2"/>
<g opacity="1.0">
<rect x="255" y="78.0" width="180" height="240" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="408.0" cy="121.2" r="18.0" fill="#888888"/>
<circle cx="314.4" cy="150.0" r="12.6" fill="#888888"/>
<rect x="294.6" y="169.2" width="39.6" height="100.8" fill="#888888"/>
<circle cx="377.4" cy="178.8" r="10.8" fill="#888888"/>
<rect x="359.4" y="195.6" width="36.0" height="74.4" fill="#888888"/>
<rect x="255" y="270.0" width="180" height="2" fill="#888888"/>
</g><g opacity="1.0">
<rect x="465" y="78.0" width="180" height="240" fill="#888888" stroke="#888888" stroke-width="2"/>
<circle cx="618.0" cy="121.2" r="18.0" fill="#d9d9d9"/>
<circle cx="524.4" cy="150.0" r="12.6" fill="#d9d9d9"/>
<rect x="504.6" y="169.2" width="39.6" height="100.8" fill="#d9d9d9"/>
<circle cx="587.4" cy="178.8" r="10.8" fill="#d9d9d9"/>
<rect x="569.4" y="195.6" width="36.0" height="74.4" fill="#d9d9d9"/>
<rect x="465" y="270.0" width="180" height="2" fill="#d9d9d9"/>
<circle cx="596.4" cy="166.8" r="10.8" fill="#9313ce"/>
</g>
<circle cx="450" cy="440" r="30" fill="#231f20"/>
<circle cx="469.0" cy="440.0" r="5" fill="#ffffff"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Zwei Fenster: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Nutzt die zwei Screens als Paar.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Das ganze Bild in beiden Aufnahmen, man vergleicht mit den Augen.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Leicht zu verstehen und zu bauen.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Der Blick springt hin und her, kleine Änderungen findet man schwer.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Wirkt eher wie eine Vitrine als wie Entdecken.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Der Regler wählt nur, er erkundet nicht.</p>' %}
  </div>
</section>
