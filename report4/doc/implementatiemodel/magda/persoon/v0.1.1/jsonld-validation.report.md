#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/magda/persoon/v0.1.1/all-persoon.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-08T15:36:51.367Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-08T15:36:51.573Z warn: [JsonLdValidationService]: Found sentence without a '.': 'Plaats waar de Persoon het grootste deel van de tijd verblijft binnen de jurisdictie waarvan hij Inwoner is. Dit wordt doorgaans officieel vastgesteld en geregistreerd in het bevolkingsregister. Kan in praktijk verschillend zijn van de feitelijke verblijfplaats' for subject: [urn:oslo-toolchain:de099dc1385d817cf323fe0e3f42c68714378ca9a8014d48935f334518528536](all-persoon.jsonld#L607)

2026-12-08T15:36:51.579Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-08T15:36:51.580Z info: [JsonLdValidationService]: Validation found 1 sentences with spelling mistakes or abbreviations.

2026-12-08T15:36:51.580Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:36:51.580Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-08T15:36:51.580Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/magda/persoon/v0.1.1/all-persoon.jsonld -o /tmp/reportlines  

