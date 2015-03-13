- Linux:
 - loogikaviga: serdi dialoogil ei tööta ristike, esc ega cancel nupp (result: ok)
 - gui: dialoogil võiks see vale PIN koht olemata olla ja pin sisestuse ning nuppude vahel vah olla
 - ux: PINpadi puhul ei kuvata dialooge (ei sisestamise juhendamiseks ega vale PIN-i puhul, kohe küsitakse uuesti pin-i)
 - ux: samas aknas teistkordselt sign() vajutades kuvatakse sertifikaadi valiku dialoog brauseri akna taga (pole aktiivne).
- Windows:
 - bug: kui pin läheb lukku, tagastatakse "technical error"
 - bug/ux: kui PIN juba on lukus, tuleb ikkagi PIN sisestuse aken ette (ja peale sisestust ja "card blocked" teadet tagastatakse technical error)
 - bug: OK 3821 PIN dialoog kargab ette aga sureb kohe samas maha (vale parameeter pakun) ja tagastab "technical_error"
 - wishlist: PIN dialoogi akna ikoon ?
- OSX:
  - pin_blocked ei kuvata dialoogi (ux?)
  - ux: pinpadil vale pinni sisestades ei kuvata dialoogi (ja sama counter käib lõpuni)



Extension:
- paigaldamise ja võimaliku eemaldamise eripärade teema dokumenteerida
- ikoonid ja pildid korda
- peale auto-installi ei avata Windowsil vähemalt koheselt "tervitusleht" (aga tuli järgmisel brauseri käivitusel)

Undefined:
- valid serdi ja tõmbad kaardi välja. mida tagastab sign()?