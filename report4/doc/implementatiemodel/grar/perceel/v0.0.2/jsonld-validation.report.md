#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/grar/perceel/v0.0.2/all-perceel-im.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl --labelWhitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLOthema-perceel/refs/heads/master/labelWhitelist.json  

2026-12-18T11:03:10.812Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-18T11:03:10.818Z info: [JsonLdValidationService]: Loaded 1 labels into label whitelist

2026-12-18T11:03:10.906Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-18T11:03:10.906Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-18T11:03:10.906Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-18T11:03:10.906Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-18T11:03:10.906Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/grar/perceel/v0.0.2/all-perceel-im.jsonld -o /tmp/reportlines  

