#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/basisregisters/changefeeds/v0.2.0/all-basisregisters-changefeeds.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-22T10:07:28.839Z info: [JsonLdValidationService]: Loaded 65 URI prefixes into whitelist

2026-12-22T10:07:28.969Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-22T10:07:28.969Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-22T10:07:28.969Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-22T10:07:28.969Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-22T10:07:28.969Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/basisregisters/changefeeds/v0.2.0/all-basisregisters-changefeeds.jsonld -o /tmp/reportlines  

