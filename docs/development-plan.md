# Migrering till GPT Byggaren 1.7.1

1. Inventera main (31ea184) – klart.
2. Projektmodell: bevara sex skills, utöka fem till sex aktiva mål – klart.
3. Installera och självtesta 1.7.1; återför projektspecifika layout- och Engine-kontrakt – klart.
4. Bygg projekt, sex runtimes och Engine; verifiera ZIP-struktur – klart.
5. Dokumentation och filhygien: uppdatera README/PROJECT/STATUS, behåll gamla paketerare som regressionstestberoenden – klart.
6. Slutverifiera lokalt, därefter GitHub CI och verkliga värdmiljöer – se status.

Release-kandidat: 1.7.0; historisk VERSION bibehålls för Plan A/B/C-regressioner. GitHub Release-taggen styr paketversionen. Motorversionen är 1.7.1, med återförda projektspecifika adapterfixar. Ingen release eller merge utförd.
