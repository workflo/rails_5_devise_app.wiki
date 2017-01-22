## Grundprinzip

Jeder User bekommt bei der Anmeldung ein RSA-Schlüsselpaar. Der öffentliche Schlüssel wird direkt in der DB abgelegt. 
Der private Schlüssel wird per DES3 mit dem Passwort des Users verschlüsselt und ebenfalls in der DB abgelegt.

Jedes Dokument, das der User anlegt, wird mit einem neuen Zufallsschlüssel symmetrisch verschlüsselt. Dieser Zufallsschlüssel wird mit dem öffentlichen Schlüssel des Users verschlüsselt und in der DB abgelegt.

Will der User das Dokument einem weiteren User B zugänglich machen, wird der Dokumentenschlüssel erst mit seinem privaten Schlüssel entschlüsselt und danach mit dem öffentlichen Schlüssel von B verschlüsselt und ebenfalls in der DB abgelegt.

Damit kann man ein Dokument beliebig vielen Usern zugänglich machen. Für jeden User, der das Dokument lesen können soll, wird dazu der Dokumentenschlüssel speziell für den jeweiligen User verschlüsselt abgelegt.

Wenn ein User sein Passwort ändern möchte, muss nur sein privater Schlüssel erst mit dem alten Passwort entschlüsselt und danach mit dem neuen Passwort verschlüsselt werden.

## Probleme

Schwierig wird es, wenn ein User sein Passwort vergisst. Dabei hilft dann eigentlich nur ein zweiter, automatisch generierter _Wiederherstellungsschlüssel_ (sprich: ein langes Passwort, das bei der Anmeldung generiert wird), das sich der User am besten einmal abschreiben oder ausdrucken sollte, um auch beim Verlust seines persönlichen Passworts noch wieder an seine Daten zu gelangen. Mit diesem Schlüssel wird dann auch initial der private Schlüssel des Users verschlüsselt, so das für jeden User immer insgesamt zwei unterschiedlich verschlüsselte Versionen seines privaten Schlüssels vorliegen.