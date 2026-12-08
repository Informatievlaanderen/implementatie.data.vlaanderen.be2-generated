#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/magda/persoon/v0.3.0/all-persoon.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-08T15:37:05.067Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-08T15:37:05.366Z error: [JsonLdValidationService]: Found missing class or attribute (^voorkeursnaam): [urn:oslo-toolchain:22702863f7b74ef6e2390b69dfa5f4a9a440c9fa7657367e7593134061062a39](all-persoon.jsonld#L3069) in Vocabulary

2026-12-08T15:37:05.367Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-08T15:37:05.368Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:37:05.368Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:37:05.368Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-08T15:37:05.368Z info: [JsonLdValidationService]: Validation found 1 missing referenced classes or attributes.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/magda/persoon/v0.3.0/all-persoon.jsonld -o /tmp/reportlines  

