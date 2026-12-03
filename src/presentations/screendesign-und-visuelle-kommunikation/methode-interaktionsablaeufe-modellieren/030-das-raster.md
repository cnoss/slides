---
title: Das Raster
layout: presentation.11ty.js
slideClasses: images
status: ok
transition: zoom
speaker: |
  **Input (ca. 3 Minuten)**

  - Spalten: die vier Momente aus der Projektaufgabe, Einladen, Anfangen, Erkunden, Gehen. Eine Phase darf mehrere Spalten haben.
  - Jede Spalte ist ein Zeitpunkt im Ablauf, von links nach rechts.
  - Zeilen nacheinander erklären, beim Durchklicken.
  - Man legt nur Karten in Zellen, keine Pfeile. Die Reihenfolge ergibt sich aus der Spalte, der Übergang steht in der Zeile »Die Person handelt«.

  **Kernaussage:** Spalten sind die Zeit, Zeilen sind feste Fragen.
---

{% interlude "Das Raster", "Spalten sind die Zeit, Zeilen sind feste Fragen" %}

{% screenshot "./images/ablaufkarten-raster.png", '{"transition":"fade", "classes":"no-shadow", "width":"auto", "bu":"Vier Phasen als Spalten, sechs feste Zeilen. Sie legen nur Karten in Zellen.", "alt":"Leeres Raster der Ablaufkarten mit den Spalten Einladen, Anfangen, Erkunden, Gehen und sechs farbigen Zeilen"}' %}

<section class="simple" data-transition="fade">
  <div>
    <h1>Sechs Zeilen</h1>
    {% fragment '<p class="list"><strong>Das System zeigt:</strong> eine Zustandskarte pro Spalte, mit Skizze von Wand und Pult</p>' %}
    {% fragment '<p class="list"><strong>Die Person handelt:</strong> was sie tut und wohin das führt</p>' %}
    {% fragment '<p class="list"><strong>Ohne Eingabe:</strong> was nach 30 Sekunden passiert</p>' %}
    {% fragment '<p class="list"><strong>Vorbeigehende, Zuschauende, Nutzende erleben:</strong> drei Blickwinkel auf dieselbe Spalte</p>' %}
  </div>
</section>
