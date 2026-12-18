#||# oslo-converter-ea for diagram OSLO-PerceelImplementatie

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-Perceel-GRAR-IM.eap --diagramName OSLO-PerceelImplementatie --outputFile perceel-im.jsonld --specificationType ApplicationProfile --versionId doc/implementatiemodel/grar/perceel/v1.0.0 --baseUri https://implementatie.data.vlaanderen.be --debug true --publicationEnvironment https://implementatie.data.test-vlaanderen.be/

2026-12-18T12:06:46.370Z info: [ConnectorConverterHandler]: Ignoring hidden connector (OSLO-Perceel:OSLO-GeneriekVoc!!!:FormeelKader:(FormeelKader -> Object))

2026-12-18T12:06:46.371Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO-Perceel:RuimtelijkeEenheid:(RuimtelijkeEenheid -> RuimtelijkeEenheid))

2026-12-18T12:06:46.371Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO-Perceel:OSLO-Generiek:Gemeente:(Gemeente -> Object))

2026-12-18T12:06:46.371Z info: [ConnectorConverterHandler]: Ignoring hidden connector (Model:OSLO-Perceel:OSLO-Generiek:FormeelKader:(FormeelKader -> Object))

2026-12-18T12:06:46.374Z info: Connector Model:OSLO-Perceel:RuimtelijkeEenheid:(RuimtelijkeEenheid -> Adres) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.375Z info: Connector Model:OSLO-Perceel:OSLO-GRAR-IM:DataEnvelop:(DataEnvelop -> Links) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.375Z info: Connector Model:OSLO-Perceel:OSLO-Adres:Adres:(Adres -> Object) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.375Z info: Connector Model:OSLO-Perceel:OSLO-GRAR-IM:PerceelEnvelop:(PerceelEnvelop -> DataEnvelop) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.376Z info: Connector Model:OSLO-Perceel:OSLO-GRAR-IM:PercelenEnvelop:(PercelenEnvelop -> DataEnvelop) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.376Z info: Connector Model:OSLO-Perceel:RuimtelijkeEenheid:(RuimtelijkeEenheid -> Object) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.376Z info: Connector Model:OSLO-Perceel:KadastraalPlanperceel:(KadastraalPlanperceel -> RuimtelijkeEenheid) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:46.376Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/grar/perceel/v1.0.0/all-perceel-im.jsonld -o /tmp/reportlines  

