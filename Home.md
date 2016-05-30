Welcome to the WBA-Aufgabe-25.04.2016 wiki!

*1. Erklären Sie den Unterschied zwischen der Nutzung von http als transport protocol und der Nutzung als application protocol!**

**2. Wenn man die Beschreibung eines Web Service als contract betrachtet: welche Informationen müssen dann in einem Überblick über den contract eines RESTful Web Service enthalten sein?**

Die Ressource und deren Methode bzw. Repräsentation und Beschreibung.
(Tabelle: Ressourcendarstellung)

| Ressource  | HTTP-Verb |  Beschreibung |  
| ------------- | ------------- | -----------| 
| /retailer  |  GET  | Listet alle Händler auf |
| /retailer/{:id}  |  GET  | Gibt Information über Händler zurück |
| /retailer  |  POST  | Erstellt einen neuen Händler |
| /retailer/{:id}  |  PUT | Aktualisiert Händler |
| /retailer/{:id}  |  DELETE  | Löscht einen Händler, bzw setzt diesen inaktiv |


**3. Nennen Sie Konventionen, die helfen zu entscheiden, ob zur Übermittlung von Daten vom Client an den Server PUT oder POST verwendet werden soll!**

POST legt eine neue Ressource an und PUT editiert eine bereits erstellte Ressource.

Use PUT when you can update a resource completely through a specific resource. For instance, if you know that an article resides at http://example.org/article/1234, you can PUT a new resource representation of this article directly through a PUT on this URL.

If you do not know the actual resource location, for instance, when you add a new article, but do not have any idea where to store it, you can POST it to an URL, and let the server decide the actual URL.

(Quelle: http://restcookbook.com/HTTP%20Methods/put-vs-post/)

**4. Unter welchen Bedingungen bezeichnet man ein http Verb als idempotent, unter welchen als safe?**

Safe methods are HTTP methods that do not modify resources. 
Safe methods are methods that can be cached, prefetched without any repercussions to the resource. 

An idempotent HTTP method is a HTTP method that can be called many times without different outcomes.

| HTTP-Methode  | idempotent |  safe |  
| ------------- | ------------- | -----------| 
| OPTIONS 	| yes 	        | yes |
| GET 	        | yes           | yes |
| HEAD 	        | yes           | yes |
| PUT 	        | yes 	        | no |
| POST 	        | no            | no |
| DELETE        | yes 	        | no |
| PATCH 	| no 	        | no |


**5. Zu welchem Zweck werden Entity Tags (ETags) in RESTful Architekturen verwendet?**

Sie überprüfen, ob sich eine Ressource verändert hat (bei Änderung des eindeutigen Strings beim Request).

**6. Erklären Sie die Verwendung des rel Attributs in AtomPub!**
Atom wird in der Computertechnik als Überbegriff für zwei Standards genutzt: Das Atom Syndication Format (ASF), ein XML-Format, ermöglicht den plattformunabhängigen Austausch von Informationen z. B. für Web-Feeds. Das Atom Publishing Protocol (APP, wobei sich AtomPub eingebürgert hat) wurde geschaffen, um das Erstellen und Bearbeiten von Webressourcen auf der Basis von einfachem HTML und XML zu ermöglichen. Die beiden Atom-Standards bieten somit die Möglichkeit, Webinhalte zu bearbeiten und zu verbreiten.