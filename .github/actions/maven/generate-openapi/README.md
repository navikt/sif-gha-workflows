generate-openapi
========================

Dette er ein custom composite action som genererer ny openapi.json ut frå java koden.

Krever at kildekoden er satt opp likt nok som k9-sak sidan ein del filer blir skrive/lest til/frå hardkoda katalogstier.

Viss ny openapi.json er forskjellig frå tidlegare, commit og push endringer til branch.

### Inputs

- _readerToken_: secrets.READER_TOKEN frå kallande workflow. Nødvendig for at maven install skal fungere.
- _commitToken_: github token med tilgang til å committe til repoet. Nødvendig for at commit av oppdatert openapi.json skal fungere.
- _openapiFilePath_: sti til generert json fil, relativt til rot av repoet. Konvensjon er at denne skal ende med "openapi.json", feks. "web/src/main/resources/openapi-ts-client/k9-sak.openapi.json". Standardverdi: "web/src/main/resources/openapi-ts-client/openapi.json"

### Outputs

- _haschanged_: true viss køyring av action førte til endring (og commit) av openapi.json
- _openapiVersion_: versjonsnr frå generert openapi.json

