#||# oslo-converter-ea for diagram Wegenvignetregistratie

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-wegenvignetregistratie-IM.eap --diagramName Wegenvignetregistratie --outputFile wegenvignetregistratie.jsonld --specificationType Vocabulary --versionId doc/vocabularium/magda/wegenvignetregistratie/v0.1.0 --baseUri https://implementatie.data.vlaanderen.be --debug true --publicationEnvironment https://implementatie.data.dev-vlaanderen.be/

2026-12-16T15:26:30.417Z info: Connector Model:Wegenvignetregistratie:OSLO-Voertuigregistratie:Registratie:(Registratie -> Nummerplaat) is not an association with a source role. Ignoring this connector.

2026-12-16T15:26:30.419Z info: Connector Model:Wegenvignetregistratie:Schema.org:Voertuig:(Voertuig -> MotorSpecificatie) is not an association with a source role. Ignoring this connector.

2026-12-16T15:26:30.419Z info: Connector Model:Wegenvignetregistratie:OSLO-Wegenvignetregistratie:Wegenvignetregistratie:(Wegenvignetregistratie -> Registratie) is not an association with a source role. Ignoring this connector.

2026-12-16T15:26:30.419Z info: Connector Model:Wegenvignetregistratie:OSLO-Voertuigregistratie:Registratie:(Registratie -> Voertuig) is not an association with a source role. Ignoring this connector.

2026-12-16T15:26:30.420Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/magda/wegenvignetregistratie/v0.1.0/all-wegenvignetregistratie.jsonld -o /tmp/reportlines  

