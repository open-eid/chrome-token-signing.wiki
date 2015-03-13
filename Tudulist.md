- Linux:
 - loogikaviga: serdi dialoogil ei tööta ristike, esc ega cancel nupp (result: ok)
 - gui: dialoogil võiks see vale PIN koht olemata olla ja pin sisestuse ning nuppude vahel vah olla
 - ux: PINpadi puhul ei kuvata dialooge (ei sisestamise juhendamiseks ega vale PIN-i puhul, kohe küsitakse uuesti pin-i)
 - ux: samas aknas teistkordselt sign() vajutades kuvatakse sertifikaadi valiku dialoog brauseri akna taga (pole aktiivne).
- Windows:
 - bug: kui pin läheb lukku, tagastatakse "technical error", ei anta kasutajale teadet - ticket olemas IB-3836
 - bug/ux PIN dialoog jääb ette kui PIN on lukustunud (Edasi võib piiramatult PIN-i sisestada, kuigi PIN juba blokeerunud). Ainus viis seda eest ära saada on cancel. - ei suuda korrata autentimise kasutusloos
 - bug/ux kui sisestatud vale pin on vähem kui 5 märki siis näitab et katseid on 3 jäänud (ka pärast kaardi blokeerumist) - ei suuda korrata, counter väheneb
 - bug/ux: kui PIN juba on lukus, tuleb ikkagi PIN sisestuse aken ette. Ainus viis seda eest ära saada on cancel - teadaolevalt ei saa seda osa mõjutada, vana ticket IB-2069
 - bug: OK 3821 PIN dialoog kargab ette aga sureb kohe samas maha (vale parameeter pakun) ja tagastab "technical_error" - ei suuda korrata
 - wishlist: PIN dialoogi akna ikoon ? - teadaolevalt ei saa muuta Windowsi dialoogi
- OSX:
  - pin_blocked ei kuvata dialoogi (ux?)
  - ux: pinpadil vale pinni sisestades ei kuvata dialoogi (ja sama counter käib lõpuni)



Extension:
- paigaldamise ja võimaliku eemaldamise eripärade teema dokumenteerida
- ikoonid ja pildid korda
- peale auto-installi ei avata Windowsil vähemalt koheselt "tervitusleht" (aga tuli järgmisel brauseri käivitusel)

Undefined:
- valid serdi ja tõmbad kaardi välja. mida tagastab sign()?