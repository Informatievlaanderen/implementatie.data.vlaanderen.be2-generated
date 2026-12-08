#||# oslo-jsonld-validator   

#||# -------------------------------------  

#||# command: oslo-jsonld-validator --input /tmp/workspace/report4/doc/implementatiemodel/magda/persoon/v0.0.2/all-persoon.jsonld --whitelist https://raw.githubusercontent.com/Informatievlaanderen/OSLO-UML-Transformer/refs/heads/configuration/whitelist.json --specificationType ApplicationProfile --publicationEnvironment implementatie.data.vlaanderen.be --language nl  

2026-12-08T15:36:44.853Z info: [JsonLdValidationService]: Loaded 63 URI prefixes into whitelist

2026-12-08T15:36:45.053Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon for subject: [urn:oslo-toolchain:3e3274344655bc1a68f11ce246e669616c15e1573f3d450f64ec93eba24316a4](all-persoon.jsonld#L147)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#Probleemdetail for subject: [urn:oslo-toolchain:70cf0af69f117d9dfd821fd936aab6f227b38c006e960d5afd41720cdd036c7a](all-persoon.jsonld#L453)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#VdipEnvelope for subject: [urn:oslo-toolchain:97a5ac13a850f97e892bcb591fe070882e4aef0625f07d7c79128a9e99634526](all-persoon.jsonld#L512)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#AangegevenAdres for subject: [urn:oslo-toolchain:d9ea7e2c3d18f20d357fce2f43ac5f15f08426b35f87c5c4d433630b3ea2e0b2](all-persoon.jsonld#L760)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#Postadres for subject: [urn:oslo-toolchain:c91714356b6c7da013201f23460d1be2b0399624e267a85c0f1df6322980fb81](all-persoon.jsonld#L979)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#Referentieadres for subject: [urn:oslo-toolchain:644f2365a204b7b8a732390e25ffb05fa1e3b51d9bb7e6f8ec6a47f32d7e6ecf](all-persoon.jsonld#L1014)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#VerblijfplaatsBuitenlandDomicilie for subject: [urn:oslo-toolchain:6c8563199f6c094897abf06663e474fe4c1384cdf11d7d7f7c3c14dfedd6d22c](all-persoon.jsonld#L1049)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#VerblijfplaatsBuitenland for subject: [urn:oslo-toolchain:024ca88aa63b0c6017d9264dc0bb69788d4cb4ce1c80d1bbf40065c96e50b6c9](all-persoon.jsonld#L1084)

2026-12-08T15:36:45.054Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#WettelijkVerblijf for subject: [urn:oslo-toolchain:31246fdbd81e60282339a0d67671477a84346501c9d6942c3814fb9bede23c93](all-persoon.jsonld#L1119)

2026-12-08T15:36:45.055Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#AdministratiefBeheerder for subject: [[urn:oslo-toolchain:93f48392851633f7bce3e7a03c0b0ba3a92c09efeb2d289d9277861abd6c8cd1](all-persoon.jsonld#L4567)](all-persoon.jsonld#L1154)

2026-12-08T15:36:45.055Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#beheerder for subject: [urn:oslo-toolchain:17aa818567907af28d12a08fad3a68f958938b354871c68b747415bd0f413a8c](all-persoon.jsonld#L3629)

2026-12-08T15:36:45.055Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#heeftInwonerschap for subject: [urn:oslo-toolchain:9d9226634451c6d515fa92cabcd8875d13e6ca09913f2d2e57f14ded1dbc3ee7](all-persoon.jsonld#L3951)

2026-12-08T15:36:45.055Z warn: [JsonLdValidationService]: Found non-whitelisted assigned URI: https://test.data.vlaanderen.be/ns/magda/persoon#heeftPersoonsrelatie for subject: [urn:oslo-toolchain:ca8dd95315d242459c32d4f8561bf088feaa03e682402ff926d8f1fa51267e2c](all-persoon.jsonld#L4065)

2026-12-08T15:36:45.057Z warn: [JsonLdValidationService]: Found abbreviation 'ih' in sentence 'Belangrijke gebeurtenis ih leven ve persoon.' for subject: [urn:oslo-toolchain:3a924e2b9158e2789e39844db686f2e0c5d0a79583afc5bf6a7aee05cda3c7bd](all-persoon.jsonld#L305), replace with 'in het'

2026-12-08T15:36:45.057Z warn: [JsonLdValidationService]: Found abbreviation 've' in sentence 'Belangrijke gebeurtenis ih leven ve persoon.' for subject: [urn:oslo-toolchain:3a924e2b9158e2789e39844db686f2e0c5d0a79583afc5bf6a7aee05cda3c7bd](all-persoon.jsonld#L305), replace with 'van een'

2026-12-08T15:36:45.058Z warn: [JsonLdValidationService]: Found sentence without a '.': 'Identificator van de AdministratieveEenheid' for subject: [urn:oslo-toolchain:19f10fbdf83f79804cdaf9613fd6b2a17aeb4a98b5c940b2e943e14486f5eaeb](all-persoon.jsonld#L2725)

2026-12-08T15:36:45.059Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'In de rechtspraak betreft het een persoon (in de wettelijke betekenis, ttz met eigen rechtspersoonlijkheid) van de menselijke soort, ttz een fysiek persoon. Tegenhanger is de rechtspersoon, een juridische constructie die een private of publieke organisatie dezelfde rechtspersoonlijkheid geeft als een natuurlijk persoon (kan bv ook schulden hebben, contracten afsluiten, aangeklaagd worden etc).' for subject: [[urn:oslo-toolchain:edfcac56a241620ce740b3a0aa12e8c908fbbfcfe4d1e98aa813227f3f19c862](all-persoon.jsonld#L4470)](all-persoon.jsonld#L156), replace with 'het is te zeggen'

2026-12-08T15:36:45.059Z warn: [JsonLdValidationService]: Found abbreviation 'bv' in sentence 'In de rechtspraak betreft het een persoon (in de wettelijke betekenis, ttz met eigen rechtspersoonlijkheid) van de menselijke soort, ttz een fysiek persoon. Tegenhanger is de rechtspersoon, een juridische constructie die een private of publieke organisatie dezelfde rechtspersoonlijkheid geeft als een natuurlijk persoon (kan bv ook schulden hebben, contracten afsluiten, aangeklaagd worden etc).' for subject: [[urn:oslo-toolchain:edfcac56a241620ce740b3a0aa12e8c908fbbfcfe4d1e98aa813227f3f19c862](all-persoon.jsonld#L4470)](all-persoon.jsonld#L156), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.059Z warn: [JsonLdValidationService]: Found abbreviation 'bv' in sentence 'Doorgaans is dit register een bevolkingsregister maar het kan bv ook een kiesregister zijn. De ingeschreven gegevens hebben betrekking op de identeit (vb naam en voornaam) en de Verblijfplaats vd persoon en op belangrijke levensgebeurtenissen zoals geboorte, huwelijk, overlijden etc. Deze gegevens worden typisch geregistreerd door de overheid, ze bieden de ingeschreven persoon wettelijke bescherming en laten de overheid toe om basisstatistieken op te stellen over zijn bevolking.' for subject: [urn:oslo-toolchain:7371303fba49763aac9dca5045e5aaff7279bae1097bb085cc4a7c5af02d1cc0](all-persoon.jsonld#L601), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.059Z warn: [JsonLdValidationService]: Found abbreviation 'vb' in sentence 'Doorgaans is dit register een bevolkingsregister maar het kan bv ook een kiesregister zijn. De ingeschreven gegevens hebben betrekking op de identeit (vb naam en voornaam) en de Verblijfplaats vd persoon en op belangrijke levensgebeurtenissen zoals geboorte, huwelijk, overlijden etc. Deze gegevens worden typisch geregistreerd door de overheid, ze bieden de ingeschreven persoon wettelijke bescherming en laten de overheid toe om basisstatistieken op te stellen over zijn bevolking.' for subject: [urn:oslo-toolchain:7371303fba49763aac9dca5045e5aaff7279bae1097bb085cc4a7c5af02d1cc0](all-persoon.jsonld#L601), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.059Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Doorgaans is dit register een bevolkingsregister maar het kan bv ook een kiesregister zijn. De ingeschreven gegevens hebben betrekking op de identeit (vb naam en voornaam) en de Verblijfplaats vd persoon en op belangrijke levensgebeurtenissen zoals geboorte, huwelijk, overlijden etc. Deze gegevens worden typisch geregistreerd door de overheid, ze bieden de ingeschreven persoon wettelijke bescherming en laten de overheid toe om basisstatistieken op te stellen over zijn bevolking.' for subject: [urn:oslo-toolchain:7371303fba49763aac9dca5045e5aaff7279bae1097bb085cc4a7c5af02d1cc0](all-persoon.jsonld#L601), replace with 'van de'

2026-12-08T15:36:45.059Z warn: [JsonLdValidationService]: Found abbreviation 'ih' in sentence 'Plaats waar de Persoon het grootste deel van de tijd verblijft binnen de jurisdictie waarvan hij Inwoner is. Dit wordt doorgaans officieel vastgesteld en geregistreerd ih bevolkingsregister. Kan in praktijk verschillend zijn van de feitelijke verblijfplaats.' for subject: [urn:oslo-toolchain:de099dc1385d817cf323fe0e3f42c68714378ca9a8014d48935f334518528536](all-persoon.jsonld#L636), replace with 'in het'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'bv' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:0844ae6744c15efd314dabd86bfd02e69737cee89d4b98fd268298309326d58e](all-persoon.jsonld#L795), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'ed' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:0844ae6744c15efd314dabd86bfd02e69737cee89d4b98fd268298309326d58e](all-persoon.jsonld#L795), replace with 'en dergelijke'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'dmv' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:0844ae6744c15efd314dabd86bfd02e69737cee89d4b98fd268298309326d58e](all-persoon.jsonld#L795), replace with 'door middel van'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'mbv' in sentence 'De definitie heeft betrekking op Belgische adressen. In andere landen kan een adres eventueel verwijzen naar andere geografisch objecten (niet gebouweenheid of perceel) of bestaan uit andere aanduidingen (verschillend van huisnummer en busnummer) of uit andere componenten dan straatnaam, gemeentenaam of postcode. Alternatieve adresaanduidingen dan huisnummer of busnummer (bv ingangaanduiding, trapaanduiding, verdiepaanduiding...) of een gebouwnaam of kamernaam ed zijn mogelijk dmv een associatie met adresuitbreiding. Uitwisseling van buitenlandse adressen moet gebeuren mbv het object adresvoorstelling.' for subject: [urn:oslo-toolchain:0844ae6744c15efd314dabd86bfd02e69737cee89d4b98fd268298309326d58e](all-persoon.jsonld#L795), replace with 'met behulp van'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb de naam van het gehucht waarin het adres ligt.' for subject: [urn:oslo-toolchain:c89683060c9db3e114cdd14753c2c61cece2a2d276b4789ddbaa605db0876189](all-persoon.jsonld#L1267), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'vd' in sentence 'Type vd string slaat op het identificatiesysteem (incl de versie ervan), de string zelf op de eigenlijke identificator.' for subject: [urn:oslo-toolchain:140351f2003d13d00da8eabb92d12d4e8f12de83331fea1afe7ba129349fa1da](all-persoon.jsonld#L1311), replace with 'van de'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'incl' in sentence 'Type vd string slaat op het identificatiesysteem (incl de versie ervan), de string zelf op de eigenlijke identificator.' for subject: [urn:oslo-toolchain:140351f2003d13d00da8eabb92d12d4e8f12de83331fea1afe7ba129349fa1da](all-persoon.jsonld#L1311), replace with 'inclusief'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'tbv' in sentence 'Specialisatie van Adresvoorstelling:locatieaanduiding tbv Belgische adressen.' for subject: [urn:oslo-toolchain:8c1b8128d89ff06a271dfd0e759f1a82792ba71fa06ea91dc0aa2b885d244461](all-persoon.jsonld#L1449), replace with 'ten behoeve van'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Zoals beschreven in <a href="https://www.rfc-editor.org/rfc/rfc7231">rfc7231</a>. Bvb 404 voor "Not Found".' for subject: [urn:oslo-toolchain:11a2cbe081e5d6a6b3a68038bebc15c543c8f6d2b0786dd2407216272356acf1](all-persoon.jsonld#L2432), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.060Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb verwijzing naar de request.' for subject: [urn:oslo-toolchain:59e941854d78469d5024722bbd1e09bfce6c12524081bbcd99566512b3395cc8](all-persoon.jsonld#L2514), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.061Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'Dit ter aanvulling van een HTTP statuscode, bvb bij een 400 (Bad request) statuscode om aan te geven waarom de request slecht was. Gebaseerd op <a href="https://www.rfc-editor.org/rfc/rfc7807">rfc7807</a>.' for subject: [urn:oslo-toolchain:70cf0af69f117d9dfd821fd936aab6f227b38c006e960d5afd41720cdd036c7a](all-persoon.jsonld#L453), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.061Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'In het Rijksregister bedoeld voor personen in het Wachtregister, ttz voor voorlopig ipv defintief ingeschreven personen.' for subject: [urn:oslo-toolchain:d9ea7e2c3d18f20d357fce2f43ac5f15f08426b35f87c5c4d433630b3ea2e0b2](all-persoon.jsonld#L760), replace with 'het is te zeggen'

2026-12-08T15:36:45.061Z warn: [JsonLdValidationService]: Found abbreviation 'Bvb' in sentence 'Bvb in het geval van mobiele woning (tytpisch binnenscheepvaart), dakloosheid, hechtenis (zonder woonst), opdracht in het buitenland (typuisch voor militairen) edm.' for subject: [urn:oslo-toolchain:644f2365a204b7b8a732390e25ffb05fa1e3b51d9bb7e6f8ec6a47f32d7e6ecf](all-persoon.jsonld#L1014), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.061Z warn: [JsonLdValidationService]: Found abbreviation 'ttz' in sentence 'Persoon in het buitenland gedomicilieerd bij een diplomatieke post ipv op een BelgischAdres, ttz zonder nog een hoofdverblijfplaats in België en dus ook niet daar tijdelijk afwezig.' for subject: [urn:oslo-toolchain:6c8563199f6c094897abf06663e474fe4c1384cdf11d7d7f7c3c14dfedd6d22c](all-persoon.jsonld#L1049), replace with 'het is te zeggen'

2026-12-08T15:36:45.061Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'Voor gevallen waar wettelijk een verblijplaats is bepaald, bvb bij kinderen wanneer de ouders niet meer samenleven. Bedoeld voor wanneer de persoon daar (nog) niet officieel zijn hoofdverblijfplaats heeft.' for subject: [urn:oslo-toolchain:31246fdbd81e60282339a0d67671477a84346501c9d6942c3814fb9bede23c93](all-persoon.jsonld#L1119), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.061Z warn: [JsonLdValidationService]: Found abbreviation 'bvb' in sentence 'In het Rijksregister gebruikt wanneer de inschrijving in het register niet meer geldig is, bvb omdat de persoon uit het register is geschrapt of een eerdere registratie werd geannuleerd of de persoon is overleden etc.' for subject: [urn:oslo-toolchain:5309df99a2c2318539f59a95072df33cc54be861e59b9f5284fae7cb7c4a79cb](all-persoon.jsonld#L3439), replace with 'bijvoorbeeld'

2026-12-08T15:36:45.068Z error: [JsonLdValidationService]: Found missing class or attribute (woonvorm): [urn:oslo-toolchain:4e33a2f8e33ad17f88eda18ce126d513e28c224f638bbf194b8e9377d510d905](all-persoon.jsonld#L3331) in Application Profile

2026-12-08T15:36:45.068Z error: [JsonLdValidationService]: Found missing class or attribute (vorigeRegistratie): [urn:oslo-toolchain:d5c95f81739443139678f5cb408c12e3bbb5bdcb5bebb366d25ea92fda55bd27](all-persoon.jsonld#L3483) in Application Profile

2026-12-08T15:36:45.069Z info: [JsonLdValidationService]: Validation found 13 non-whitelisted assigned URIs

2026-12-08T15:36:45.069Z info: [JsonLdValidationService]: Validation found 17 sentences with spelling mistakes or abbreviations.

2026-12-08T15:36:45.069Z info: [JsonLdValidationService]: Validation successful! All labels seem to be valid, no spelling mistakes or abbreviations found.

2026-12-08T15:36:45.069Z info: [JsonLdValidationService]: Validation successful! All base URIs seem to be valid.

2026-12-08T15:36:45.069Z info: [JsonLdValidationService]: Validation found 2 missing referenced classes or attributes.

#||# command: node /app/report_lines_links.js -i /tmp/workspace/report4/doc/implementatiemodel/magda/persoon/v0.0.2/all-persoon.jsonld -o /tmp/reportlines  

