PHP wird nicht mehr verwendet.

# TwitterPost.php

Die TwitterPost-Klasse ist verantworlich, Posts auf unserem Twitteraccount abzusetzen.  
Tokens für die Twitter-Api werden aus der Configuration-Klasse geholt.

```php
 $twitterPost = new TwitterPost();
 $twitterPost->sendPost('Hello Twitter');
```  
``sendPost('')`` gibt True zurück, falls beim Post kein Fehler aufgetreten ist.