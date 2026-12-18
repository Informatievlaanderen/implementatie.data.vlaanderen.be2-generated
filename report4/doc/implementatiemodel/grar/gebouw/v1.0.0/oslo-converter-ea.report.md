#||# oslo-converter-ea for diagram GRAR-Gebouwregister

#||# -------------------------------------

#||# command: oslo-converter-ea --umlFile OSLO-Gebouwenregister-implementatiemodel.eap --diagramName GRAR-Gebouwregister --outputFile gebouw-im.jsonld --specificationType ApplicationProfile --versionId doc/implementatiemodel/grar/gebouw/v1.0.0 --baseUri https://implementatie.data.vlaanderen.be --debug true --publicationEnvironment https://implementatie.data.test-vlaanderen.be/

2026-12-18T12:06:43.420Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Perceel:RuimtelijkeEenheid:(RuimtelijkeEenheid -> Object) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.423Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Gebouw:Gebouw:(Gebouw -> Object) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.423Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Gebouw:Gebouweenheid:(Gebouweenheid -> Object) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.423Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Adres:Adres:(Adres -> Object) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.424Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Gebouw:Gebouw:(Gebouw -> RuimtelijkeEenheid) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.424Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Perceel:RuimtelijkeEenheid:(RuimtelijkeEenheid -> AdresseerbaarObject) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-Gebouw:Gebouweenheid:(Gebouweenheid -> AdresseerbaarObject) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-GRAR-IM:DataEnvelop:(DataEnvelop -> Envelope) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-GRAR-IM:GebouwenEnvelop:(GebouwenEnvelop -> DataEnvelop) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-GRAR-IM:GebouwEnvelop:(GebouwEnvelop -> DataEnvelop) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:SF:Punt:(Punt -> Geometrie) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:SF:Polygoon:(Polygoon -> Geometrie) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-GRAR-IM:GebouweenhedenEnvelop:(GebouweenhedenEnvelop -> DataEnvelop) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.425Z info: Connector Model:Implementatiemodel-GRAR-Adres:OSLO-GRAR-IM:GebouweenheidEnvelop:(GebouweenheidEnvelop -> DataEnvelop) is not an association with a source role. Ignoring this connector.

2026-12-18T12:06:43.426Z info: [PackageConverterHandler]: No value found for tag "baseURI" in package (Model). Using fallback URI (http://todo.com/) instead.

#||# -------------------------------------

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/grar/gebouw/v1.0.0/all-gebouw-im.jsonld -o /tmp/reportlines  

