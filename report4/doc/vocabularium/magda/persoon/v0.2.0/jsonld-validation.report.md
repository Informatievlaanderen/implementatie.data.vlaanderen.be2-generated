#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/magda/persoon/v0.2.0/all-persoon.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-08T15:37:03.827Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-08T15:37:04.179Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-08T15:37:04.179Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:37:04.179Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:37:04.179Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-08T15:37:04.179Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/magda/persoon/v0.2.0/all-persoon.jsonld -o /tmp/reportlines  

