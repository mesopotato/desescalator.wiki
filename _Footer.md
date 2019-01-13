Einleitung:

Da Agile Methoden zur Softwareentwicklung mittlerweile hoch angesehen sind, lernten wir im Modul 426 mit der Scrum Methode umzugehen. Einige von uns kannten Scrum bereits durch die UBS. Wie sagt man so schön? Man ist nie ausgelernt. Also versuchten auch diejenigen, die schon mit dem Thema vertraut waren von diesem Modul zu profitieren.
Als Auftrag galt es ein gesamtes Projekt im Stil von Scrum zu erstellen. So wurden auch die entsprechenden Rollen verteilt und Sprints geplant sowie gereviewt.

Projekt:

Unsere Idee war es, einen in einer Webapplikation eingebauten Trigger zu entwickeln, welcher auf gewisse Stichworte von Twitter Posts reagieren kann. Z.B. suchen wir nach dem Wort Freiheit und auf unserer Webseite werden nun sämtliche mit unserem Account verbundenen Tweets wiedergeben, welche dieses Wort enthalten. Man kann zum Beispiel auch einen beliebigen Post über die Applikation tweeten.

Implementierung:

Am Anfang funktionierte die Zusammenarbeit und die Implementierung reibungslos. Dank unserem übersichtlichen Backlog wusste jeder was zu tun war und die Arbeiten wurden effizient aufgeteilt. Der Product Owner war immer da zur Rückendeckung und verbreitete im Team ein gutes unterstützendes Gefühl. 
Die Hauptarbeit war eine Verbindung zu Twitter erstellen. Die Appliaktion war schwierig zu programmieren und brauchte mehr Stunden als zuerst vorgesehen. Umso schöner, dass sie nun explizite Tweets anhand von "Kärtchen" wiedergeben kann, auf diese mit einem freiwählbaren Text antworten kann und die herausgefilterten Tweets retweeten kann. Da die Applikation jedoch immer weiter tweetete und auch auf gewisse anstössige Posts antwortete fiel sie auf und Twitter beschränkte die Rechte der Applikation auf "nur lesend". Dieses Problem konnte vorübergehend durch das erstellen und registrieren einer neuen Applikation gelöst werden .
Ein grosses Problem ist, dass die Applikation nicht mit dem offenen Stream aufhört solange der Server läuft. Es können zwar neue zusätzliche Such- und Antwortkriterien in den Stream gespeist werden, jedoch kann nicht der Steram ganz abgestellt und mit komplett neuen Parametern gestartet werden. Dies müsste laut verschiedenen Quellen (siehe readme) möglich sein jedoch führen diese Erklärungen alle ins leere. Das heisst wenn die Applikation abgeschaltet werden soll, muss der Prozess im Terminal mit ^C beendet werden. Immerhin wird im Programm die stop() funktion ausgeführt, die von der Twitterdokumentation beschrieben wird, wenn auf dem Frontend der "END" Button betätigt wird. Ebenfalls gibt es einige Schönheitsmakel, die mit etwas Liebe aus dem Weg geräumt werden könnten. Ebenfalls eine Pein war, die CI mit Travis und Code Coverage mit CodeCov zu implementieren. Man geht zuerst davon aus das solche Sachen gut dokumentiert sein müssten. Da jedoch mit Node.js und vielen Packages gearbeitet wurde, welche ja noch relativ neu sind, musste man dafür viel Zeit in AUsprobieren investieren bis dann irgendwann etwas funktionierte. 

Fazit:

Das Arbeiten mit Scrum bereitete dem gesamten Team grosse Freude. Besonders weil die Rollen jeden Sprint rotiert haben. Wir bemerkten, dass die Arbeit viel effizienter erledigt werden kann. Zudem tat das daily Standup enorm gut, um allfällige Probleme aus dem Weg zu schaffen. Zudem halfen die Retrospectives und Sprint Reviews, um immer den Überblick über das Gesamtprojekt zu bewahren und entsprechen das Zeitmanagement unter Kontrolle zu behalten.
Alles in allem war dieses Modul in unseren Augen ein grosser Erfolg.