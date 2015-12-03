# Thema: Feeds2Paper

Gruppennummer: 007

**Problem: **User haben häufig Newsfeeds unterschiedlicher Formate und aus verschiedenen Quellen (RSS, Atom, …) abonniert. Dabei ist schwierig, sich einen schnellen und guten Überblick zu verschaffen. 

**Idea:  **RSS und Atom Feeds zusammentragen und in einen  LaTeX Zeitungsartikel umwandeln. Dazu müssen RSS und Atom Feeds in ein gemeinsames Metamodell gebracht werden. Aus dem gemeinsamen Metamodell werden die Artikel erstellt. Das gewünschte Layout wird durch ein Metamodell festgelegt und mit Constraints versehen. Evtl. können die Feeds mit weiteren Informationen angereichert werden (Volltext, Bilder, Personen, Orte usw. identifizieren)


**Benefit: **Einen nostalgischen Überblick über aktuelle Themen geben. Man kann Newsfeeds als hübsche Zeitungsartikel konsumieren. Optional werden Artikel automatisch mit passenden Bildern oder auch Kartenausschnitten erweitert.

**Action:** 
RSS und Atom in ein unifiziertes Metamodel bringen
Ggf. Metamodel anreichern (Volltext, Bilder, Clustering, …)
Metamodell für das Layout erstellen und dafür Constraints  einbinden, z.B. geeignete Darstellungsweisen finden (Anzahl Spalten, Schriftgröße, farbliche Markierungen, Format usw.)
Export des Layout Metamodels mittels LaTeX Template


**Technologien:** RSS, Atom, Ecore, OCL, Xtext, LaTeX Compiler, evtl. Google Maps