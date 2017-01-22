Jeder User bekommt bei der Anmeldung ein RSA-Schlüsselpaar. Der öffentliche Schlüssel wird direkt in der DB abgelegt. 
Der private Schlüssel wird per DES3 mit dem Passwort des Users verschlüsselt und ebenfalls in der DB abgelegt.

Jedes Dokument, das der User anlegt, wird mit einem neuen Zufallsschlüssel symmetrisch verschlüsselt. Dieser Zufallsschlüssel wird mit dem öffentlichen Schlüssel des Users verschlüsselt und in der DB abgelegt.

Will der User das Dokument einem weiteren User B zugänglich machen, wird der Dokumentenschlüssel erst mit seinem privaten Schlüssel entschlüsselt und danach mit dem öffentlichen Schlüssel von B verschlüsselt und ebenfalls in der DB abgelegt.
