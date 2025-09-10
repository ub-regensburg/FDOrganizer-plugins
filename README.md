# Beschreibung

Dieses Repositorium enthält Plugins für den [FDOrganizer](https://github.com/ub-regensburg/FDOrganizer).
Ohne Installation des FDOrganizer können die Plugins nicht genutzt werden.
Es können einzelne Plugins in eine bestehende Installation des FDOrganizer kopiert werden, um diese nachzunutzen oder für die eigene Einrichtung anzupassen.

# Für Entwickler

Grundsätzlich können die Plugins alle Ressourcen nutzen, die auch dem FDOrganizer selbst zur Verfügung stehen, z.B.

* Python-Klassen und -Bibliotheken
* RAM und CPU
* Speicherbereiche

## Zu implementierendes Interface

Plugins müssen lediglich die Funktionen implementieren, die auch im mitgelieferten Dummy-Plugin enthalten sind und die Rückgabewerte beachten, die im fdorganizer in `server/source_import.py` verarbeitet werden.


1. `login()` - Authentifizierung für das Drittsystem mit Passwort, o.ä

    * Parameter
        * request: Der unveränderte HTTP Request vom Browser im Flask-Format 
        
    * Rückgabetyp: Eine `web_response()` mit einem dauerhaften Auth-Token vom Drittsystem, das bei jeden folgenden Aufruf mitgegeben wird 

1. `get_toplevel()` - Fragt den Einstiegspunkt für das Drittsystem an

    * Parameter
        * request: siehe oben
        * auth: Das Auth-Token das von login() zurückgegeben wurde

    * Rückgabetyp: Ein dictionary mit zwei items: 

        * 'folders'
        * 'documents'

        Beide sind Listen der jeweiligen Elemente 

1. `get_collection()` - Anzeige des Inhalts eines Ordners

    * Parameter
        * collection_id: String, der den Ordner eindeutig identifiziert
        * request: siehe oben
        * auth: siehe oben

    * Rückgabetyp: Ein dictionary wie bei `get_toplevel()`

1. `get_files_with_metadata()` - Import von Dateien aus dem Drittsystem

    * Parameter
        * ids: Liste von Strings die alle zu importierenden Dateien eindeutig identifizieren
        * request: siehe oben
        * auth: siehe oben
        
    * Rückgabetyp: Eine Liste mit einem dictionary pro File. Das dictionary besteht aus 2-3 items:
        * 'document' - FDO-Repräsentation der Datei in der Datenbank
        * 'file' - Binärdaten der Datei als BytesIO
        * 'metadata'(OPTIONAL) - Metadaten der Datei im FDO-Format
