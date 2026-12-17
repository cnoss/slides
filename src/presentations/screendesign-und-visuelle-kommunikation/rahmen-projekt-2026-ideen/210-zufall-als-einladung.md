---
title: "Zufall als Einladung"
layout: presentation.11ty.js
slideClasses: wrap
status: ok
transition: none
speaker: |
  **Idee 15 (ca. 1 Minute)**

  Das System wählt ein Werk. Wer bleibt, bleibt, wer weiterdreht, bekommt das nächste. Kein Auswahlschritt, man ist sofort im Bild.

  Achtung Datensatz: Nicht jedes Werk hat Infrarot, Röntgen und UV (Zustandstabelle). Der Zufall sollte nur Werke wählen, bei denen es etwas zu entdecken gibt.

  Gut kombinierbar mit dem Ruhezustand: Das System wechselt alle paar Minuten von selbst.
---

{% statement "Zufall als Einladung", "Das System wählt ein Werk. Wer bleibt, bleibt, wer weiterdreht, bekommt das nächste." %}

{% frame '{"stage": "#ffffff", "bu": "Das System hat ein Werk gewählt.", "animate": false}' %}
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
{% frame '{"stage": "#ffffff", "bu": "Weiterdrehen: ein anderes Werk, hier im Querformat.", "animate": false}' %}
<g opacity="1.0">
<rect x="120" y="110" width="360" height="260" fill="#d9d9d9" stroke="#888888" stroke-width="2"/>
<circle cx="210.0" cy="201.0" r="32.4" fill="#888888"/>
<rect x="174.0" y="234.8" width="72.0" height="91.0" fill="#888888"/>
<rect x="300.0" y="188.0" width="126.0" height="130.0" fill="#888888"/>
<rect x="120" y="333.6" width="360" height="2" fill="#888888"/>
</g>
<circle cx="300" cy="530" r="30" fill="#231f20"/>
<circle cx="319.0" cy="530.0" r="5" fill="#ffffff"/>
{% endframe %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Zufall als Einladung: Stärken und Schwächen</h1>
    {% fragment '<p class="list"><strong>Stärke:</strong> Kein Auswahlschritt, man ist sofort im Bild.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Jeder Besuch ist anders.</p>' %}
    {% fragment '<p class="list"><strong>Stärke:</strong> Passt gut zum Ruhezustand.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Wer ein bestimmtes Werk sucht, findet es nicht.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Werke ohne technische Aufnahmen bieten wenig zum Vergleichen.</p>' %}
    {% fragment '<p class="list"><strong>Schwäche:</strong> Zufall kann beliebig wirken.</p>' %}
  </div>
</section>
