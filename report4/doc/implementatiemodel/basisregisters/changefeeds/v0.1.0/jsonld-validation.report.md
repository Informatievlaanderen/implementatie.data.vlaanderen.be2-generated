#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/basisregisters/changefeeds/v0.1.0/all-basisregisters-changefeeds.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-22T08:31:41.042Z info: [JsonLdValidationService]: Loaded 65 URI prefixes into whitelist

2026-12-22T08:31:41.171Z warn: [JsonLdValidationService]: Found sentence without a '.': 'Bijvoorbeeld: gemistEvent, inhoudCorrectie' for subject: [urn:oslo-toolchain:165f72af548020ccf8df3f4087c02b4bc8415f2fed1dea6b2e8fc9d8de58c127](all-basisregisters-changefeeds.jsonld#L1196)

2026-12-22T08:31:41.176Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-22T08:31:41.176Z info: [JsonLdValidationService]: Validation found 1 sentences with spelling mistakes or abbreviations.

2026-12-22T08:31:41.176Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-22T08:31:41.176Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-22T08:31:41.176Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/basisregisters/changefeeds/v0.1.0/all-basisregisters-changefeeds.jsonld -o /tmp/reportlines  

