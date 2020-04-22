`includes/activities.inc.phpactivities.inc.php`

## Activities
Activities sind die Inhalte, welche auf der Zorg Start-
seite angezeigt werden. Man kann sich das ähnlich der
Facebook Startseite vorstellen. Damit soll ersichtlich
sein, wer was wo kürzlich gemacht hat.
Der User hat aber die Möglichkeit, dies zu unterdrücken
wenn der die entsprechende Option in seinem Profil de-
aktiviert.
Dennoch wird aber die Zorg Startseite mit solchen Act-
ivities gefüllt werden - wem das nicht gefällt, muss
in seinem Profil die Zooomclan Startseite aktivieren.
Diese Klasee benutzt folgende Tabellen aus der DB:
	activities, activities_areas, activities_votes

### Package
\zorg\Activities
### TODO
<p>make Activities a Global Class-Object!</p>
<p>Acitivities-String nicht mehr parsed in die DB-speichern, sondern nur die String-Referenz</p>
<p>Change saved Acitivies-Strings in DB to be sprintf() compatible, e.g.: &quot;sprintf('%s<br/><br/><a href="%s%s">%s</a>&quot;, 'hat ein neues Hunting z Spiel auf der Karte cruiser city 2 er&ouml;ffnet.', '<a href="https://zorg.local">https://zorg.local</a>', '/smarty.php?tpl=103&amp;game=728')&quot; - but save only placeholder-reference to strings.array.php &amp; activity_area = strings.array.php[type]. Add fallback for existing Activities-Strings - or do a DB-Cleanup of the old hardcoded Strings.</p>




### Classes</h2><a href="../classes/Activities.html"><abbr title="\Activities">Activities</abbr></a>: *Activities Class*



