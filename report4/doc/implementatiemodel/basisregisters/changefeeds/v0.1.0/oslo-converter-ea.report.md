#||# oslo-converter-ea for diagram Basisregisters-Changefeeds

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-CloudEventsLD.eap --diagramName Basisregisters-Changefeeds --outputFile basisregisters-changefeeds.jsonld --specificationType ApplicationProfile --versionId doc/implementatiemodel/basisregisters/changefeeds/v0.1.0 --baseUri https://implementatie.data.vlaanderen.be --debug true --publicationEnvironment https://implementatie.data.test-vlaanderen.be/

2026-12-22T11:21:55.688Z info: Connector Model:CloudEvents:CloudEvent:(CloudEvent -> Literal) is not an association with a source role. Ignoring this connector.

2026-12-22T11:21:55.690Z info: Connector Model:Basisregisters-Changefeeds:Wijzigingsevent:(Wijzigingsevent -> CloudEvent) is not an association with a source role. Ignoring this connector.

2026-12-22T11:21:55.690Z info: Connector Model:Basisregisters-Changefeeds:Wijziging:(Wijziging -> Attribuutswijziging) is not an association with a source role. Ignoring this connector.

2026-12-22T11:21:55.690Z info: Connector Model:RDF:JSON:(JSON -> Literal) is not an association with a source role. Ignoring this connector.

2026-12-22T11:21:55.690Z info: Connector Model:Basisregisters-Changefeeds:Wijziging:(Wijziging -> Correctie) is not an association with a source role. Ignoring this connector.

2026-12-22T11:21:55.690Z info: Connector Model:Basisregisters-Changefeeds:Wijziging:(Wijziging -> Transformatie) is not an association with a source role. Ignoring this connector.

2026-12-22T11:21:55.691Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/basisregisters/changefeeds/v0.1.0/all-basisregisters-changefeeds.jsonld -o /tmp/reportlines  

