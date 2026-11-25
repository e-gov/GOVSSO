---
permalink: News
---

<img src='img/el_regionaalarengu_fond_horisontaalne.jpg' width="350" height="200" alt="Euroopa Liit Euroopa Regionaalarengu Fond"/>

# Uudised

**13.11.2026**

**Täiendus 25.11.2026:** `govsso-demo.ria.ee` keskkonnas tehti muudatus 23.11.2026. `govsso.ria.ee` keskkonnas toimub muudatus 08.12.2026. Peatükis 7.1.2 loetletud juursertifikaatide hulgast on eemaldatud GTS Root R2.

## Detsembris 2026 muutuvad `govsso-demo.ria.ee` ja `govsso.ria.ee` keskkonnas TLS juursertifikaadid ja IP-aadressid.

• Palume klientidel, kes on oma teenuses usaldanud DigiCert juursertifikaati (DigiCert Global Root G2), lisada enne muudatust usaldusankruks kõik peatükis 7.1.2 loetletud juursertifikaadid. DigiCert Global Root G2 jääb loendisse.<br/>
• Palume klientidel, kes on oma teenuses usaldanud vahesertifikaati või otse TLS lõppolemi sertifikaati (`*.ria.ee`), asendada enne muudatust usaldusankur peatükis 7.1.2 loetletud juursertifikaatidega.<br/>
• Toetatud TLS protokolli versioonid ja šifrikomplektid on kirjeldatud peatükis 7.1.2.1. Uue nõudena lisandub SNI tugi.<br/>
• Kui klientrakendusest GovSSO-sse väljuv võrguliiklus on piiratud IP-aadresside järgi, palume lubada ühendused kõigile peatüki 9 tabeli neljandas veerus toodud aadressidele.<br/>
• Kui taustakanali väljalogimise otspunkt on piiratud IP-aadresside järgi, palume lubada päringud kõigilt peatüki 9 tabeli viiendas veerus toodud aadressidelt.<br/>

Täpsemalt TLS ühenduste usaldamisest: [https://e-gov.github.io/GOVSSO/TechnicalSpecification#712-verifying-the-tls-connection-to-endpoints](TechnicalSpecification#712-verifying-the-tls-connection-to-endpoints)<br/>
TLS ühenduse parameetritest: [https://e-gov.github.io/GOVSSO/TechnicalSpecification#7121-tls-connection-parameters](TechnicalSpecification#7121-tls-connection-parameters)<br/>
IP-aadressidest: [https://e-gov.github.io/GOVSSO/TechnicalSpecification#9-environments](TechnicalSpecification#9-environments)

Kui Teil esineb probleeme või küsimusi, siis palun võtke meiega ühendust [klient@ria.ee](mailto:klient@ria.ee).

___
**12.11.2025**
## 12.11.2025 vahetub TLS sertifikaat `govsso-demo.ria.ee` keskkonnas ja `govsso.ria.ee` keskkonnas.
• Klientidel, kes on oma teenuses usaldanud senist DigiCert juursertifikaati (DigiCert Global Root G2), ei ole vajalik muudatusi teha.<br/>
• Palume klientidel, kes on oma teenuses usaldanud senist DigiCert vahesertifikaati (DigiCert Global G2 TLS RSA SHA256 2020 CA1), asendada usaldusankur juursertifikaadiga ([DigiCert Global Root G2](https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem)).<br/>
• Palume klientidel, kes on oma teenuses usaldanud otse Riigi autentimisteenuse TLS lõppolemi sertifikaati (`*.ria.ee`), asendada enne vahetusaega usaldusankur juursertifikaadiga ([DigiCert Global Root G2](https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem)).<br/>

Täpsemalt TLS ühenduste usaldamisest: [https://e-gov.github.io/GOVSSO/TechnicalSpecification#712-verifying-the-tls-connection-to-endpoints](TechnicalSpecification#712-verifying-the-tls-connection-to-endpoints). Kui Teil esineb teenusega probleeme, siis palun võtke meiega ühendust [klient@ria.ee](mailto:klient@ria.ee).

___

**07.05.2025**
## Alates 30.04.2025 on GovSSO demokeskkonnas (`https://govsso-demo.ria.ee/`) võimalik testida autentimist Thales testkaartidega
GovSSO demokeskkond (`https://govsso-demo.ria.ee/`) võimaldab alates 30.04.2025 testida autentimist Thales testkaartidega. Täpsem informatsioon uute Thales testkaartide tellimise ja kasutamise kohta on leitav [id.ee](https://www.id.ee/artikkel/thales-id-kaart/) artiklist.

Oluline on meeles pidada, et uute Thales testkaartide kasutamiseks tuleb paigaldada Thalese testkaardi toega ID-tarkvara ning antud kaardi autentimise ja allkirjastamise sertifikaadid tuleb laadida [https://ocsp-test.eidpki.ee/ui/](https://ocsp-test.eidpki.ee/ui/) keskkonda GOOD olekuga.

GovSSO ja TARA-ga liidestunud infosüsteeme uue Thales ID-kaardi kasutuselevõtt ei mõjuta, kuid autentimise toimimist on siiski soovitatav üle testida. Kui teie infosüsteem teostab peale autentimist ka allkirjastamist, tuleb kindlasti testida ka allkirjastamise toimimist.

Uued Thales ID-kaardid tulevad kasutusele 2025. aasta novembris, kuid soovitatav on testida võimalikult varakult.

___

**22.10.2024**
## Pääsutõendi võimaluse lisandumine

GovSSO hakkab toetama pääsutõendi (_access token_) väljastamist. Pääsutõendi väljastus on klientrakenduse põhine ning antud funktsionaalsuse kasutamiseks tuleb vastav soov registreerida (saates kirja [klient@ria.ee](mailto:klient@ria.ee)).

Sarnaselt identsustõendile (_ID token_) väljastatakse pääsutõend [identsustõendipäringu](TechnicalSpecification#62-id-token-request) ja [seansi uuendamise päringu](TechnicalSpecification#63-session-update-request) vastustes ning see on JWT vormingus. Pääsutõendi kehtivusaeg (vahemikus 1-15 minutit) ja sihtrühmad tuleb klientrakenduse põhiselt kokku leppida.

Pääsutõendit saab klientrakendus kasutada kui soovib enda süsteemi üles ehitada selliselt, et teatud _back-end_ komponendid ei tea kasutaja seansi olekut, vaid API päringutel valideerivad pääsutõendit. Kokkuvõttes võimaldab pääsutõendi kasutamine toetada klientrakendustel [https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-browser-based-apps) juures välja toodud _"6.1. Backend For Frontend (BFF)"_ ja _"6.2. Token-Mediating Backend"_ arhitektuurimustreid.

Kirjeldatud funktsionaalsuse lisandumisel GovSSO-sse anname sellest teada koos vastava dokumentatsiooniga.

___

**07.02.2024**
## Näidisklient

[GovSSO example client](Example) leht kirjeldab GovSSO näidisklientrakendust. Näidisklient on implementeeritud Java platvormil ja demonstreerib kõiki vooge, mida GovSSO liidestuja peab implementeerima (autentimine, seansi uuendamine, väljalogimine, taustakanali väljalogimine). Koodibaas on mõeldud õppeotstarbeliseks uurimiseks, seda ei saa _out of the box_ toodangus kasutada.

[Demo](Demo) leht kirjeldab näidiskliendi kahte paigaldust, mis on avalikult kättesaadavad demonstreerimise ja testimise eesmärgil. Need paigaldused on integreeritud GovSSO teenuse demokeskkonnaga (`govsso-demo.ria.ee`) ja demonstreerivad kõiki ülalnimetatud GovSSO kliendi vooge.

___

**26.10.2023**
## 07.11.2023 vahetub TLS sertifikaat `govsso-demo.ria.ee` keskkonnas ja 14.11.2023 vahetub `govsso.ria.ee` keskkonnas.
• Palume klientidel, kes on oma teenuses usaldanud senist DigiCert juursertifikaati (DigiCert Global Root CA), lisada enne vahetusaega usaldusankruks uus DigiCert juursertifikaat ([DigiCert Global Root G2](https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem)) ja eemaldada pärast vahetusaega senine juursertifikaat.<br/>
• Palume klientidel, kes on oma teenuses usaldanud senist DigiCert vahesertifikaati (DigiCert TLS Hybrid ECC SHA384 2020 CA1), asendada usaldusankur kas juursertifikaadiga või lõppolemi sertifikaadiga.<br/>
• Palume klientidel, kes on oma teenuses usaldanud otse Riigi autentimisteenuse TLS lõppolemi sertifikaati (`*.ria.ee`), lisada enne vahetusaega usaldusankruks [uus lõppolemi sertifikaat](https://github.com/e-gov/TARA-Doku/blob/master/certificates/star_ria_ee_valid_until_2024-11-17.crt) ja eemaldada pärast vahetusaega senine lõppolemi sertifikaat.<br/>

Täpsemalt TLS ühenduste usaldamisest: [https://e-gov.github.io/GOVSSO/TechnicalSpecification#712-verifying-the-tls-connection-to-endpoints](TechnicalSpecification#712-verifying-the-tls-connection-to-endpoints). Kui Teil esineb teenusega probleeme, siis palun võtke meiega ühendust [klient@ria.ee](mailto:klient@ria.ee).

___

**18.10.2023**
## Makett

[GovSSO mock](Mock) leht kirjeldab GovSSO makettrakenduse kasutust. GovSSO makett on rakendus, mis serveerib GovSSO protokolli klientrakendustele. Selle põhilised kasutusalad on:
* Võimaldada klientrakendustel arendada ja testida liidestust GovSSO protokolliga. Erinevalt GovSSO teenuse demokeskkonnast (`govsso-demo.ria.ee`) saab maketti kasutada ilma RIA-le liitumistaotlust esitamata ja ka internetiühenduse puudumisel või suletud võrkudes.
* Pakkuda testimiseks sobivaid andmeid arendus- ja testkeskkondadele. Erinevalt GovSSO teenuse demokeskkonnast (`govsso-demo.ria.ee`) võimaldab makett tagastada suvalisi kasutajaandmeid klientrakendusele ja seda on automaattestidega lihtsam kasutada. Erinevalt GovSSO demokeskkonnast võib maketti kasutada ka infosüsteemi koormustestimise stsenaariumites.

Enne infosüsteemi toodangukeskkonna liidestamist GovSSO toodangukeskkonnaga (`govsso.ria.ee`) peab vähemalt üks infosüsteemi keskkond olema liidestatud GovSSO demokeskkonnaga (`govsso-demo.ria.ee`) ja liidestus peab olema testitud kasutades GovSSO demokeskkonda. Peamised testistenaariumid on leitavad [siit](Testing). Enne GovSSO demokeskkonnaga liidestumist võib kasutusele võtta ka maketi ja liidestust testida vastu maketti. Makett tagastab GovSSO protokolli kohaseid vastuseid ja võimaldab simuleerida mitmeid veaolukordi. Kõik valideerimised GovSSO maketis ei ole praegu nii ranged nagu GovSSO demokeskkonnas.

___

**20.03.2023**
## Seansi uuendamise lahenduse muutus
Senine seansi uuendamise mehhanism (autentimispäringu perioodiline kordamine taustal `prompt=none&id_token_hint=...` lisaparameetritega) sõltus veebisirvikutes kolmanda osapoole küpsiste toest. Selleks, et vähendada riski veebisirvikutes kolmanda osapoole küpsiste käitumise muutuste osas ning suurendada GovSSO protokolli vastavust OpenID Connect ja OAuth standarditele, on seansi uuendamise mehhanism asendatud teistsugusega: uuendusluba (_refresh token_).

GovSSO seansi kehtivuse põhimõte jääb samaks. Autentimisvoo ([4.1 Authentication process](TechnicalSpecification#41-authentication-process)) käigus saab klientrakendus GovSSO käest isikuandmete tõendi (_Identity Token_ ehk _ID Token_), millel on lühike kehtivusaeg (tavaliselt 15 minutit, kuid klientrakendus ei tohi seda eeldada, vaid peab kehtivusaja alati lugema isikuandmete tõendi `exp` väitest). Klientrakendus tohib kasutajal lubada sisse logitud olla ainult isikuandmete tõendi kehtivusaja vältel. Enne isikuandmete tõendi kehtivusaja lõppu peab klientrakendus sooritama GovSSO seansi uuendamise, et saada uus isikuandmete tõend, mis kehtib järgneva ajaperioodi jooksul. Kui GovSSO seanssi ei ole õnnestunud uuendada ja viimase GovSSO isikuandmete tõendi kehtivusaeg on ületatud, peab klientrakendus logima kasutaja välja.

GovSSO seansi uuendamise voo ([4.2 Session update process](TechnicalSpecification#42-session-update-process)) ülesehitus on muutunud, kasutatakse uuendusluba (_refresh token_). Autentimisvoo käigus saab klientrakendus GovSSO käest `id_token` kõrval ka `refresh_token` väärtuse. `refresh_token` väärtus ei ole klientrakenduse poolt kuidagi tõlgendatav ega parsitav, vaid on sõne, mille peab klientrakendus kasutaja seansiga seotult meelde jätma, et seda järgmisel uuendamise päringul GovSSO-le tagasi saata. GovSSO seansi uuendamise päring ([6.3 Session update request](TechnicalSpecification#63-session-update-request)) on [OpenID Connect standardi järgne Refresh Token päring](https://openid.net/specs/openid-connect-core-1_0.html#RefreshTokens) - selle peab sooritama klientrakenduse _back-end_ server GovSSO teenusesse. See on sarnane autentimisvoo käigus sooritatud isikuandmete tõendi päringuga [6.2 ID Token request](TechnicalSpecification#62-id-token-request), aga päringu kehaks tuleb määrata esialgsest autentimisvoost või viimasest uuendamisest saadud `refresh_token` väärtus. GovSSO arvestab aktiivse uuendusloana ainult viimati väljastatud `refresh_token`'it - uuendamispäring lubab sisendina ainult kõige viimast uuendusluba, uuendamispäring väljastab vastuses uue uuendusloa ja muudab eelmise kehtetuks. Uuendamispäringu vastuses sisaldub uue `refresh_token` väärtuse kõrval ka uus `id_token` väärtus - uus isikuandmete tõend, mis kehtib järgneva ajaperioodi jooksul. Uuendusluba kehtib sama kaua kui sama vastusega saadud isikuandmete tõend. Iga uuendamise käigus saadud isikuandmete tõendile rakendada samu tuvatoiminguid, mis autentimisvoo käigus saadud isikuandmete tõendile ([7.1 Verification of the ID Token and Logout Token](TechnicalSpecification#71-verification-of-the-id-token-and-logout-token)).

GovSSO seansi uuendamist tohib klientrakendus sooritada ainult siis, kui kasutajal on veebisirvikus klientrakenduse leht veel avatud. Selle tagamiseks peab seansi uuendamise protsessi algatama veebisirvikust - kaks minutit enne isikuandmete tõendi kehtivuse lõppu sooritab veebisirvikus klientrakenduse leht taustal JavaScriptiga päringu klientrakenduse _back-end_ serverisse; klientrakenduse _back-end_ sooritab selle käigus päringu GovSSO teenusesse ja õnnestumisel tagastab klientrakenduse lehe JavaScripti taustapäringu vastuseks uue isikuandmete tõendi kehtivuse aja, et veebisirvikus klientrakenduse leht teaks, millal algatada järgmine seansi uuendamise taustapäring JavaScriptiga.

Lisaks soovime liidestujate tähelepanu juhtida järgmistele teemadele:
* Klientrakenduse (ehk infosüsteemi) seansi pikkus ei tohi olla sõltuv GovSSO seansi uuendamise intervallist (ehk GovSSO isikuandmete tõendi kehtivusest). Erinevatel infosüsteemidel võib olla vajadus oma seansi pikkust määrata väga erinevalt: näiteks pankadel on tüüpiliselt väga lühike, kui kasutaja 5 minuti jooksul pole aktiivne olnud, siis logitakse välja; mõni teine infosüsteem võib soovida seda näiteks poole tunni või tunni aja peale määrata. Seetõttu soovitame eristada kaks erinevat asja:
  * GovSSO seansi uuendamise päringud; need algatada alati isikuandmete tõendi `exp` miinus 2 minutit hetkel (hetkeseisuga tuleksid siis praktikas umbes 13. minutil, 26. minutil jne pärast esialgset autentimist). GovSSO seansi uuendamise päringuid sooritada selle loogika järgi alati seni kuni infosüsteemi enda seanss kehtib.
  * Infosüsteemi enda seansi kestvus ja mis tingimustel seda arvestatakse. See loogika ei pea puutuma GovSSO-sse. Näiteks kui infosüsteemil on soov oma seanssi kehtivana hoida 60 minutit kasutaja viimasest aktiivsusest ja mille iganes järgi seda aktiivsust arvestada, siis see ei puutu GovSSO-sse ja GovSSO selles osas mingeid ettekirjutusi ei tee. GovSSO poolest on vajalik ainult see, et seni kuni lõppkasutajal on veebisirvikus infosüsteemi aken/sakk avatud ning infosüsteemi enda seanss on infosüsteemi enda loogika järgi veel kehtiv, et siis infosüsteem algataks veebisirvikust JavaScripti taustapäringu GovSSO seansi uuendamiseks iga kord kui GovSSO isikuandmete tõendi `exp`'ini on jäänud 2 minutit või vähem.
* Kui veebisirvikus sooritada taustapäring JavaScriptiga klientrakenduse _back-end_ serverile 2 minutit enne GovSSO isikuandmete tõendi aegumist, et signaliseerida GovSSO seansi uuendamise vajadust, aga see mingil põhjusel ei õnnestu (näiteks kasutajal on võrguprobleemid vms), siis seda on soovitatav veebisirvikus taustal korrata seni kuni GovSSO isikuandmete tõendi aegumine kätte jõuab. Korduvkatsete (päringute alustamise) vahele soovitame jätta lühikese pausi, näiteks 10 sekundit. Kui uuendamine ei õnnestu ja GovSSO identsustõendi aegumise hetk (`exp`) saab ületatud, siis infosüsteem peab enda poolse seansi lõpetama ja veebisirviku suunama GovSSO väljalogimisotspunkti (s.t. sooritama väljalogimispäringu vastavalt [6.4 Logout request](TechnicalSpecification#64-logout-request) peatükile, andes kaasa `id_token_hint` parameetri väärtusena viimase GovSSO isikuandmete tõendi, mis võib selleks hetkeks olla juba aegunud). Väljalogimispäringu puhul GovSSO aktsepteerib `id_token_hint` väärtusena aegunud isikuandmete tõendit, sest GovSSO poolne kasutajaseanss võib olla veel kehtiv ja kasutajale on tarvis näidata, millistesse teistesse infosüsteemidesse ta võib olla veel sisse logitud.
* Väljalogimise sooritamisel (siis kui kasutaja vajutab veebisirvikus infosüsteemi lehel logi välja, kui ka siis kui eelmises punktis kirjeldatud uuendamine ei õnnestu) tuleb esmalt lõpetada infosüsteemi enda poolne seanss ja seejärel veebisirvik suunata GovSSO väljalogimisotspunkti (s.t. sooritada väljalogimispäring vastavalt [6.4 Logout request](TechnicalSpecification#64-logout-request) peatükile). GovSSO võib omakorda saata infosüsteemile taustakanali väljalogimispäringu ([6.5 Back-channel logout request](TechnicalSpecification#65-back-channel-logout-request)), aga kui infosüsteemis sellise `sid` väärtusega seotud seanssi ei eksisteeri, siis infosüsteem peab seda ignoreerima ja tagastama taustakanali väljalogimispäringu vastuseks HTTP 200 OK olekukoodi.

___

**25.01.2023**
## Veebisirvikute küpsiste seadetest sõltuvalt esineb taustal tehtava seansi uuendamise päringutega probleeme
Vaikesätetes Safari ja Firefox lehitsejad (ning Chrome incognito režiim) ei edasta vajalikke küpsiseid domeenide vahelistel ümbersuunamistel, mille tulemusel ei õnnestu seansi uuendamine ([4.2 Session update process](TechnicalSpecification#42-session-update-process)). Oleme välja töötamas alternatiivset lahendust seansi uuendamise protsessi ja protokolli jaoks. Sellest tulenevalt soovitame hetkel mitte implementeerida kehtivas spetsifikatsioonis kirjeldatud seansi uuendamise voogu.
