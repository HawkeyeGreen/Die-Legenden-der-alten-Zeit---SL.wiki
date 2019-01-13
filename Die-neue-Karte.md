Unabhängig davon, ob bloß die aktuelle Karte überarbeitet wird oder ob es eine neue Karte geben wird, wird sich einiges für euch (und mich) ändern. Im folgenden Artikel werde ich euch erläutern, welche Änderungen euch erwarten und warum.

# Kartenauflösung
Auf der neuen Karte wird jedes Tile (jede Kartenkachel) nur noch einen Vegetationtyp und eine Reliefform aufweisen. Um dennoch eine optisch ansprechende und halbwegs interessante Welt präsentieren zu können, wird jedes aktuelle Kartenfeld in vier neue umgewandelt.

Auf der aktuellen Karte müssen ja nur Menschen entscheiden können, wie viele Bewegungskosten o.ä. ein Feld kostet - auf der neuen Karte muss das aber ein Computer können. Um diesen (und somit mir als Programmierer) die Arbeit nicht zu kompliziert (und damit fehleranfällig) zu machen, werde ich die Karteninformationen auf mehr Kacheln aufteilen.

# Provinzen
Provinzen werden jetzt zusätzlich in Regionen unterteilt. Regionen besitzen ein regionales Zentrum. Alle Ressourcen- und Arbeitserträge werden ans regionale Zentrum geleistet. In Regionen ohne besondere Zentren entsteht als regionales Zentrum ein Dorf. Ihr könnt Einflüsse aufs Dorf nehmen,  müsst es aber in der Regel nicht.

Besondere regionale Zentren sind Städte (aller Größen), Burgen und Festungen.

Alle regionalen Zentren einer Provinz sind ihrerseits leistungspflichtig an das provinzielle Zentrum. Das was bis jetzt Siedlungen/ Dörfer waren. Die alten Siedlungen/ Dörfer werden jetzt zu Provinz(haupt)städten. Es sind keine vollwertigen Städte, sondern viel mehr sehr große Dörfer mit loser Struktur und ohne spezielle Gebäude usw. Ihr könnt in Provinzstädten aber Gebäude errichten und die Provinz verwalten.

Besondere provinzielle Zentren sind: Großstädte, Burgen und Festungen.

Jedes provinzielle Zentrum ist leistungspflichtig gegenüber einem übergeordneten Zentrum.
Das kann eine Großstadt oder eine Festung sein. Das entspricht auch den aktuellen Regeln in denen einer Stadt mehrere Provinzen gehören. Jede Großstadt und Festung ist dabei ihrerseits der Hauptstadt untergeordnet.

In Zukunft erhaltet ihr vielleicht die Möglichkeit zusätzliche Organisationsschichten hinzuzufügen.

# Die einzelne Kachel
Eine einzelne Kartenkachel (ein "Tile") besitzt als Eigenschaften:

* Relief: Die Oberfläche des Terrains.
* Flora: Zum Beispiel Wald, Steppe, nördliches Grasland.
* Fauna: Tierpopulationen der Gegend.
* Ressourcen: Nicht tierische oder pflanzliche Quellen von Ressourcen, wie zum Beispiel Eisenerz o.ä.
* PoIs: Ruinen o.ä.
* Einwohner: Die Leute, die auf der Kachel leben ^^