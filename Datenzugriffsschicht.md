Die Datenbankverbindung ist mittels `Hibernate` und `JPA` umgesetzt. 
Die Datenspeicherung und das Objekt-Relationale-Mapping geschieht in der Klasse `ScoreValue` 
(Dank Annotationen wie `@Entity`...).
Eine Kategorie wie `Infrastructure` ist im Enum `Category` definiert und besitzt verschiedene Untertypen: `ScoreTypes`. 
Ein `ScoreType` besitzt den Namen der auszuführenden `NamedQuery` (auch gespeichert in `NamedQueryConstants`) die definiert ist im `ScoreValue`. Außerdem besitzt ein `ScoreType` einen `IFallOf`. Damit spart man sich die Definition von 12 Klassen, weil alles praktisch in einem Enum zu finden ist. Deshalb existiert nun eine Klasse namens `BasicPOI`, die letztendlich der Basis-Typ des vorher definierten PaintObjekts `Airplane` darstellt.

Um letztendlich an die Daten ran zu kommen muss entweder `findAll() `aufgerufen werden, oder um das 
Paint-Objekt zu bekommen `generateDrawable()`, selbiges kann man mit der Oberkategorie machen. Der Grund für das Design ist: 
- man spart sich eine Factory o.a.
- man hat direkten Zugriff auf die Daten die man braucht
- man hat die Ordnungsrelation zu den Kategorien abgebildet