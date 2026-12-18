#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/vocabularium/grar/perceel/v1.0.0/all-perceel-im-voc.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType Vocabulary --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-18T12:07:56.128Z info: [JsonLdValidationService]: Loaded 65 URI prefixes into whitelist

2026-12-18T12:07:56.214Z info: [JsonLdValidationService]: Validation successful! All assigned URIs are whitelisted.

2026-12-18T12:07:56.214Z info: [JsonLdValidationService]: Validation successful! All sentences seem to be valid, no spelling mistakes or abbreviations found.

2026-12-18T12:07:56.214Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-18T12:07:56.214Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-18T12:07:56.214Z info: [JsonLdValidationService]: Validation successful! All referenced classes and attributes seem to be included.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/vocabularium/grar/perceel/v1.0.0/all-perceel-im-voc.jsonld -o /tmp/reportlines  

