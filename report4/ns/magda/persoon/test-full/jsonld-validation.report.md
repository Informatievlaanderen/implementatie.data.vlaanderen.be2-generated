#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/ns/magda/persoon/test-full/all-persoon-full.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-17T18:18:24.960Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-17T18:18:26.280Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: http://todo.com/vluchteling for subject: [urn:oslo-toolchain:de31743dc35c690dc0c3848baa2cbd4aae75a09c1557e40f6c701208a650e496](all-persoon-full.jsonld#L12652)

2026-12-17T18:18:26.289Z warn: [JsonLdValidationService]: Found sentence without a '.': 'Soort Vluchteling' for subject: [urn:oslo-toolchain:1b201adad463d0137f8a7688ad4dcea130322f7d5823f92c21bf28be97eb0cd1](all-persoon-full.jsonld#L12242)

2026-12-17T18:18:26.338Z error: [JsonLdValidationService]: Found missing class or attribute (type): [urn:oslo-toolchain:330756790b44b1cd1523e86ee5c2ee3e901b1263c51198647e0761b815251a51](all-persoon-full.jsonld#L11660) in Vocabulary

2026-12-17T18:18:26.348Z info: [JsonLdValidationService]: Validation found 1 non-whitelisted assigned URIs

2026-12-17T18:18:26.349Z info: [JsonLdValidationService]: Validation found 1 sentences with spelling mistakes or abbreviations.

2026-12-17T18:18:26.349Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-17T18:18:26.349Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-17T18:18:26.349Z info: [JsonLdValidationService]: Validation found 1 missing referenced classes or attributes.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/ns/magda/persoon/test-full/all-persoon-full.jsonld -o /tmp/reportlines  

