#||# oslo-converter-ea for diagram Basisregisters-Changefeeds

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-CloudEventsLD.eap --diagramName Basisregisters-Changefeeds --outputFile basisregisters-changefeeds.jsonld --specificationType Vocabulary --versionId doc/vocabularium/basisregisters/changefeeds/v0.1.0 --baseUri https://implementatie.data.vlaanderen.be --debug true --publicationEnvironment https://implementatie.data.test-vlaanderen.be/

2026-12-22T09:49:55.495Z info: Connector Model:CloudEvents:CloudEvent:(CloudEvent -> Literal) is not an association with a source role. Ignoring this connector.

2026-12-22T09:49:55.497Z info: Connector Model:Basisregisters-Changefeeds:Wijzigingsevent:(Wijzigingsevent -> CloudEvent) is not an association with a source role. Ignoring this connector.

2026-12-22T09:49:55.497Z info: Connector Model:Basisregisters-Changefeeds:GRARWijziging:(GRARWijziging -> Literal) is not an association with a source role. Ignoring this connector.

2026-12-22T09:49:55.497Z info: Connector Model:Basisregisters-Changefeeds:GRARWijziging:(GRARWijziging -> Attribuutswijziging) is not an association with a source role. Ignoring this connector.

2026-12-22T09:49:55.498Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/basisregisters/changefeeds/v0.1.0/all-basisregisters-changefeeds.jsonld -o /tmp/reportlines  

