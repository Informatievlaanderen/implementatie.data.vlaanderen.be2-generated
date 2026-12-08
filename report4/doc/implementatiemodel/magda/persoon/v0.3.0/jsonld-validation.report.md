#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/magda/persoon/v0.3.0/all-persoon.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-08T15:36:53.574Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-08T15:36:53.860Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-08T15:36:53.860Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:36:53.860Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:36:53.860Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-08T15:36:53.860Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/magda/persoon/v0.3.0/all-persoon.jsonld -o /tmp/reportlines  

