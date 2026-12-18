#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/grar/adres/v0.0.1/all-adres-im-voc.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-18T12:07:53.531Z info: [JsonLdValidationService]: Loaded 65 URI prefixes into whitelist

2026-12-18T12:07:53.718Z warn: [JsonLdValidationService]: Labels must only contain alphabetical characters: '_links' for subject: [urn:oslo-toolchain:15c6754f7834b5b6476bfc4413fcd91933c921d27c6c7689ac1e00db0de77e77](all-adres-im-voc.jsonld#L4096)

2026-12-18T12:07:53.725Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-18T12:07:53.725Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-18T12:07:53.725Z info: [JsonLdValidationService]: Validation found 1 labels with spelling mistakes or abbreviations.

2026-12-18T12:07:53.725Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-18T12:07:53.725Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/grar/adres/v0.0.1/all-adres-im-voc.jsonld -o /tmp/reportlines  

