#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/cloudeventsld/v0.1.0/all-cloudeventsld.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-22T08:41:38.882Z info: [JsonLdValidationService]: Loaded 65 URI prefixes into whitelist

2026-12-22T08:41:38.945Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://w3id.org/cloudevents for subject: [urn:oslo-toolchain:38bf312d9131aea24790231c7b59d0d5f22ae724c5cd64c52e1e4f56ad47c0c6](all-cloudeventsld.jsonld#L147)

2026-12-22T08:41:38.948Z info: [JsonLdValidationService]: Validation found 1 non-whitelisted assigned URIs

2026-12-22T08:41:38.948Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-22T08:41:38.948Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-22T08:41:38.948Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-22T08:41:38.948Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/cloudeventsld/v0.1.0/all-cloudeventsld.jsonld -o /tmp/reportlines  

