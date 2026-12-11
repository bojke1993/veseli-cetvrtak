# 5. Poslovna pravila

> Pravila označena sa **(P-xx)** proističu iz odluka tima zabeleženih u poglavlju 10 (potvrđeno na intervjuu 14.10.2026.).

## 5.1 Tim i kolo

**BR-01 — Sastav tima.** Tim ima tačno četiri člana: Ivanišević, Tozislav, Lakićević, Simara. Sistem ne dozvoljava dodavanje ni brisanje članova.

**BR-02 — Sastav tiketa.** Svako kolo ima tačno 4 tipa:
- po jedan **lični tip** za svakog člana koji nije na hlađenju,
- po jedan **tip ekipe** za svakog člana koji jeste na hlađenju (P-12) ili preskače kolo zbog disciplinske mere (BR-37).

**BR-03 — Broj kola.** Redni broj kola dodeljuje sistem: `max(postojeći broj) + 1`. Ne može se uneti ručno. Ako se nezaključeno kolo obriše, njegov broj se ponovo koristi.

**BR-04 — Datum kola.** Datum i vreme otvaranja beleže se automatski (vremenska zona Europe/Belgrade) i ne mogu se menjati.

**BR-05 — Jedno aktivno kolo.** Novo kolo može da se otvori tek kada je prethodno kolo **razrešeno** (dobitno, gubitno ili poništeno). Razlog: hlađenje u novom kolu zavisi od ishoda prethodnog.

**BR-06 — Jedinstven igrač u kolu (P-16).** Isti igrač Evrolige ne može se pojaviti u dva tipa istog kola.

**BR-07 — Kolo = jedno veče (P-08).** Kolo u aplikaciji obuhvata utakmice Evrolige **jednog dana** (večeri), koji admin bira pri otvaranju kola ("dan kola"; bilo koji dan u nedelji). Svi tipovi kola moraju biti sa utakmica zakazanih tog dana (po vremenu Europe/Belgrade). Tipovi mogu biti na različitim utakmicama tog dana. Uz kolo se automatski beleži i kolo Evrolige, samo informativno.

**BR-08 — Utakmica u budućnosti.** Tip se može uneti ili izmeniti samo za utakmicu koja još nije počela. Izuzetak: predlog dat pre početka utakmice admin može prihvatiti i posle početka (tiket je odigran sa njim); takvo prihvatanje se upisuje u audit log.

## 5.2 Unos tipa i tiketa

**BR-09 — Granica (P-03).** Granica je pozitivan broj oblika **x,5** (npr. 0,5; 9,5; 14,5). **Cela granica nije dozvoljena**, pa ishod "poeni tačno jednaki granici" ne može da nastane.

**BR-10 — Uplata i uplatilac.** Uplata je pozitivan iznos u RSD sa najviše 2 decimale (BR-31). Uplatilac je tačno jedan od četiri člana (može biti i član na hlađenju).

**BR-11 — Potencijalni dobitak (P-04).** `potencijalni dobitak = uplata × ukupna kvota`.
- **Pojedinačna kvota** je obavezna za svaki tip (≥ 1,01; najviše 2 decimale): tip se ne može sačuvati bez nje, ko god da ga unosi. Član je unosi uz predlog; prihvatanjem predloga prelazi na tip; admin može da je promeni (P-22). Kvota (i granica) se može preuzeti iz ponude kladionica (BR-36) i zatim ručno promeniti.
- **Ukupna kvota** se računa automatski kao proizvod četiri pojedinačne kvote, zaokružen na 2 decimale, i ne unosi se ručno u otvorenom kolu. Dok neka kvota nedostaje, ukupna kvota nije određena i kolo se ne može zaključati.
- Pojedinačna kvota se može uneti ili promeniti i posle početka utakmice dok je kolo otvoreno (igrač, granica i smer tada ostaju zaključani).
- Posle zaključavanja: ispravka pojedinačne kvote ponovo računa ukupnu; ciljana ispravka ukupne kvote ostaje moguća uz razlog (npr. kladionica je zaokružila ili dala bonus).
- Za obračun važi ukupna kvota. Uvezena kola zadržavaju kvote iz fajla.

## 5.3 Razrešenje tipa

**BR-12 — Pogodak / promašaj.** Na osnovu konačnog broja poena igrača na utakmici (uključujući produžetke):
- smer **Više**: pogodak ako `poeni > granica`, promašaj ako `poeni < granica`;
- smer **Manje**: pogodak ako `poeni < granica`, promašaj ako `poeni > granica`;
- jednakost nije moguća jer je granica uvek x,5 (BR-09).

**BR-13 — Igrač nije zaigrao (P-01).** Ako igrač nije ulazio u igru (DNP, povreda, nije na spisku — 0 odigranih sekundi), tip je **poništen** (kvota 1,00). Ako je igrač ušao makar na kratko, tip se razrešava normalno (i sa 0 poena). DNP se zaključuje isključivo iz konačnog boxscore-a: ako poeni igrača nisu preuzeti (npr. tip je prihvaćen posle kraja utakmice), sistem prvo preuzima boxscore.

**BR-14 — Otkazana / odložena utakmica (P-02).** Ako utakmica tipa ne počne na dan kola (odložena za drugi dan ili otkazana), tip se **odmah poništava** i kolo se razrešava bez čekanja. Utakmica koja je počela na dan kola, a završila se posle ponoći, razrešava se normalno. Prekinuta utakmica koja nije završena istog dana poništava se.

**BR-15 — Izvor istine za poene (P-13).** Ishod se određuje po zvaničnom konačnom boxscore-u Evrolige. Sistem razrešava tip kada API označi utakmicu završenom, a zatim ponovo proverava podatke posle 12 sati; ako se poeni razlikuju (statistička korekcija) i to menja ishod, sistem automatski ispravlja ishod i upisuje zapis u audit log.

**BR-16 — "Sigurno" stanje tokom utakmice.** Poeni ne mogu da opadnu, pa:
- tip **Više** je *sigurno pogođen* čim `poeni > granica`;
- tip **Manje** je *sigurno promašen* čim `poeni > granica`.
Ova stanja se prikazuju odmah (FR-13), ali se konačno razrešenje i dalje beleži tek po završetku utakmice.

## 5.4 Razrešenje tiketa

**BR-17 — Status tiketa.**
- **Dobitan**: nema nijednog promašaja i bar jedan tip je pogođen.
- **Gubitan**: bar jedan tip je promašen.
- **Poništen**: sva četiri tipa su poništena (uplata se vraća).
Tiket može dobiti status *Gubitan* i pre kraja svih utakmica, čim je neki tip konačno promašen; statistika nizova se ipak ažurira tek po razrešenju svakog pojedinačnog tipa.

**BR-18 — Stvarni dobitak (P-04).**
- Dobitan tiket bez poništenih tipova: `stvarni dobitak = potencijalni dobitak`.
- Dobitan tiket sa poništenim tipom: ako su poznate pojedinačne kvote, `stvarni dobitak = uplata × ukupna kvota / proizvod kvota poništenih tipova`; u suprotnom admin mora da unese stvarni dobitak (sistem prikazuje zadatak "Unesi stvarni dobitak").
- Gubitan: 0. Poništen: jednako uplati.
- Admin uvek može ručno korigovati stvarni dobitak uz obavezan razlog (audit).

**BR-19 — Ishod kola (k/n).** Ishod se izražava kao `pogođeno / važećih`, npr. `3/4` ili `3/3 (+1 poništen)`. U raspodeli ishoda 4/4…0/4 (FR-17) računaju se samo kola sa 4 važeća tipa; kola sa poništenim tipom prikazuju se u posebnoj kategoriji "sa poništenim".

## 5.5 Nizovi, hlađenje, vatrica, blejm

**BR-20 — Niz.** Niz člana računa se nad njegovim **ličnim** tipovima, hronološki po broju kola. Pogodak produžava niz pogodaka i prekida niz promašaja i obrnuto. **Poništen tip, kolo na hlađenju i kolo sa neuplaćenim tiketom (BR-42) ne menjaju niz** (ni produžavaju ni prekidaju). Nizovi se računaju unutar jedne sezone (BR-33).

**BR-21 — Ulazak na hlađenje.** Kada niz promašaja člana dostigne **5**, član ide na hlađenje u **sledećem** kolu: ne bira lični tip, umesto njega se igra tip ekipe. Hlađenje traje tačno jedno kolo.

**BR-22 — Izlazak sa hlađenja (P-06).** Po završetku kola u kome je član bio na hlađenju, njegov niz promašaja se **resetuje na 0**. Za novo hlađenje potrebno je ponovo 5 uzastopnih promašaja.

**BR-23 — Vatrica.** Član ima aktivnu vatricu dok mu je niz pogodaka ≥ 3. Vatrica se gubi pri prvom sledećem ličnom promašaju. Poništen tip ne gasi vatricu.

**BR-24 — Brojanje vatrica (P-07).** "Broj dobijenih vatrica" raste za 1 svaki put kada niz pogodaka dostigne tačno 3. Nastavak istog niza (4, 5, …) ne donosi novu vatricu.

**BR-25 — Blejm (P-10).** Član dobija blejm kada je tiket **gubitan zbog tačno jednog promašaja**, a taj promašaj je njegov lični tip. Tipično je to ishod 3/4; pravilo važi i za ishod sa poništenim tipom (npr. 2/3 +1 poništen). Ako je jedini promašaj tip ekipe, blejm se beleži na "Ekipu".

**BR-26 — Tip ekipe (P-05).** Tip ekipe ulazi u ishod tiketa i ukupnu statistiku, ali **ne** ulazi u lične statistike, nizove, vatrice ni hlađenja nijednog člana. Za ekipu se vodi zasebna statistika (broj tipova, pogodaka, blejmova).

**BR-27 — Izbor tipa ekipe.** Tip ekipe predlažu i usaglašavaju članovi koji nisu na hlađenju (FR-08); konačan unos vrši admin. Član na hlađenju ne može predlagati tip ekipe niti svoj lični tip u tom kolu.

## 5.6 Zaključavanje i ispravke

**BR-28 — Zaključavanje.** Po zaključavanju glasanja izbori, uplata, kvota i uplatilac se ne mogu menjati kroz standardni unos. Ako admin ne zaključa kolo, a sva 4 tipa su kompletna, sistem ga **automatski zaključava** u trenutku početka prve utakmice kola. Ako tipovi nisu kompletni u tom trenutku, sistem prikazuje upozorenje adminu u aplikaciji (EKR-13), a tipovi čija je utakmica počela više se ne mogu uneti (takvi tipovi se mogu samo označiti kao poništeni).
- **Zatvaranje predloga (P-23).** U trenutku početka prve utakmice među tipovima kola zatvaraju se predlozi i glasanje članova (lični tip i tip ekipe), i onda kada nekompletno kolo ostane otvoreno za admina. Do tada član može da promeni i već prihvaćen tip — slanjem novog predloga, koji admin prihvata. Predlog dat pre zatvaranja admin može da prihvati i posle (zapisuje se u audit log ako je utakmica tog tipa već počela).

**BR-29 — Ispravka posle zaključavanja (P-09).**
1. **Otključavanje** celog kola dozvoljeno je samo dok nijedna utakmica tog kola nije počela.
2. Kada je bar jedna utakmica počela, dozvoljena je samo **ciljana ispravka**: ispravka greške u unosu (pogrešan igrač, granica, smer, iznos, kvota, uplatilac) ili ručno razrešenje tipa. Ispravka igrača/granice/smera dozvoljena je samo ako se dokaže greška u unosu (tiket kladionice), jer se tako evidentira stvarno odigrani tiket.
3. Svaka ispravka zahteva tekstualni razlog i upisuje se u audit log (staro → novo, ko, kada).
4. Ispravka pokreće rekalkulaciju (BR-30).

**BR-30 — Izvedena statistika.** Sve statistike, nizovi, hlađenja, vatrice i blejmovi su izvedeni podaci koji se mogu u svakom trenutku izračunati od nule iz istorije kola. Svaka izmena ishoda pokreće rekalkulaciju od izmenjenog kola nadalje. Ako rekalkulacija promeni status hlađenja za kolo koje je već zaključeno, sistem **ne menja** sastav tog kola, već ga označava upozorenjem "nekonzistentno hlađenje" koje admin mora da potvrdi.

## 5.7 Ostalo

**BR-31 — Valuta (P-14).** Svi iznosi su u RSD, prikaz sa separatorom hiljada i 2 decimale (npr. 1.250,00 RSD).

**BR-32 — Administrator.** U svakom trenutku postoji tačno jedan administrator (Ivanišević). Uloga se prenosi samo akcijom aktuelnog administratora (P-11).

**BR-33 — Reset na početku sezone (P-15).** Na početku nove sezone Evrolige (prvo kolo čiji dan kola pripada novoj sezoni) za sve članove se resetuju: niz pogodaka, niz promašaja, aktivna vatrica i zakazano hlađenje (član koji je sezonu završio sa 5 promašaja zaredom **ne** ide na hlađenje u prvom kolu nove sezone). Kumulativne statistike (ukupno pogodaka, blejmova, vatrica, hlađenja…) se ne brišu — prikazuju se ukupno i po sezoni. Najduži nizovi se vode po sezoni i ukupno (maksimum svih sezona).

**BR-34 — Uvezena istorijska kola (P-17).** Kola uvezena iz XLS fajla (FR-25) tretiraju se kao prava kola: ulaze u svu statistiku, nizove, hlađenja, vatrice i blejm, i podležu istim pravilima BR-12…BR-33. Pošto nemaju live podatke, njihov ishod tipa (pogodak/promašaj/poništen) uzima se iz fajla. Uvoz je dozvoljen samo dok u aplikaciji ne postoji nijedno kolo uneto kroz aplikaciju; ponovljeni uvoz zamenjuje ceo prethodno uvezeni skup. Uvezena kola dobijaju brojeve 1…N hronološki po datumu, a prvo kolo otvoreno u aplikaciji dobija N+1 (BR-03).

**BR-35 — Javni pregled (P-18).** Svi podaci osim audit loga dostupni su za pregled bez prijave, preko javnog linka. Bez prijave nije moguća nijedna izmena, predlog ni glasanje.

**BR-36 — Ponuda kladionica (P-23).** Za izabranog igrača aplikacija prikazuje ponudu poena igrača kladionica **Mozzart, Meridian i BalkanBet** (granica, kvota za više i za manje, logo i ime kladionice, vreme osvežavanja), ako je kladionica ima u ponudi i ako je ponuda dostupna. Ponuda je samo pomoć pri unosu: izbor ponude popunjava granicu, smer i kvotu, koje se i dalje mogu ručno menjati; uz tip se pamti kladionica iz čije ponude je kvota preuzeta (samo informativno, briše se ako se kvota ručno promeni). Na obračun utiču isključivo unete pojedinačne kvote (BR-11). Ako ponuda nije dostupna, kvota se unosi ručno kao i ranije. Ponuda se prati samo dok su predlozi otvoreni; posle toga se ne osvežava.

**BR-37 — Disciplinske mere (P-24).** Admin može članu izreći disciplinsku meru uz **obavezno obrazloženje** i, po želji, kolo koje je povod. Mere su:
- **Opomena** (🟨) — upozorenje bez posledica na tiket.
- **Upozorenje** (⚠️, blaža mera, dodato BR-42) — dva aktivna upozorenja = opomena.
- **Preskakanje kola** (🟥, suspenzija) — član ne bira lični tip u **sledećem kolu koje se otvori**; umesto njega se igra tip ekipe, kao kod hlađenja (BR-26, BR-27: član na suspenziji ne predlaže i ne glasa u tom kolu).

Pravila:
1. **Eskalacija:** kada član dobije **drugu aktivnu opomenu**, sistem automatski izriče preskakanje kola; obe opomene time postaju iskorišćene (brojač opomena kreće od nule).
2. Preskakanje kola se primenjuje pri otvaranju sledećeg kola (kolo koje je već otvoreno se ne menja). Ako je član u tom kolu na hlađenju, preskakanje se prenosi na prvo sledeće kolo u kome bi igrao.
3. Kolo preskočeno zbog suspenzije **nije hlađenje**: ne menja nizove, ne resetuje niz promašaja (BR-22), ne broji se u hlađenja i ne proverava se kao "nekonzistentno hlađenje". Tip ekipe u tom kolu pripisuje se Ekipi (BR-26).
4. Admin može poništiti meru, uz razlog, dok nije imala posledice: opomenu i preskakanje kola koje još nije primenjeno. Poništavanje opomene koja je dovela do (još neprimenjenog) preskakanja kola poništava i to preskakanje, a ostale opomene ponovo postaju aktivne. Primenjeno preskakanje kola se ne može poništiti.
5. Opomene ne zastarevaju i ne resetuju se na početku sezone.
6. Mere su javne (BR-35); izricanje, poništavanje i primena upisuju se u audit log.

**BR-38 — Rekordi, bedževi i „za dlaku” (P-25).** Izvedeni podaci (BR-30), računaju se iz razrešenih kola za izabrani period/sezonu, samo iz **ličnih** tipova (tip ekipe se ne pripisuje članu).
- **Promašaj „za dlaku”**: promašen tip sa poznatim konačnim poenima kod koga je razlika između poena i granice tačno **0,5** (npr. više 14,5 → 14 poena; manje 9,5 → 10 poena).
- **Rekordi** (Kuća slavnih): najveći dobitak, najveća kvota dobitnog tiketa, najveća kvota pogođenog tipa, najubedljiviji pogodak (najveća razlika poena i granice), najduži niz pogodaka i promašaja, najskuplji blejm (potencijalni dobitak tiketa 3/4), najbolnije „za dlaku” (tiket 3/4 čiji je jedini promašaj bio za dlaku). Kod izjednačenja važi raniji rekord.
- **Bedževi** člana (broj osvajanja + prvo kolo):
  - 🎯 **Snajper** — niz od 5 pogodaka zaredom (svaki put kada niz dostigne 5);
  - 🦁 **Hrabri** — pogođen tip sa kvotom ≥ 2,00;
  - 🤏 **Za dlaku** — promašaj za dlaku;
  - 🧊 **Ledeni** — hlađenje (BR-21);
  - 👑 **Kralj blejma** — član sa najviše blejmova u sezoni (samo ako je jedini prvi);
  - 💯 **Savršen mesec** — svi razrešeni lični tipovi člana u kalendarskom mesecu su pogoci (najmanje 3).
- Nijedan od ovih podataka ne utiče na tiket, nizove, hlađenje ni vatricu.

**BR-39 — Šanse tiketa (P-25).** Tokom kola aplikacija prikazuje grubu procenu verovatnoće da tip, odnosno tiket, prođe. Procena je **samo informacija**: ne utiče na obračun, statistiku ni na bilo koju odluku sistema. Pogođen/siguran tip ima šansu 100 %, promašen/siguran promašaj 0 %, poništen tip se ne računa; šansa tiketa je proizvod šansi tipova.

**BR-40 — Forma igrača (P-25).** Pri izboru igrača prikazuje se njegovih **poslednjih 5 završenih utakmica Evrolige** (poeni, protivnik, DNP ako nije ušao), poređanih **hronološki: najstarija levo, najnovija desno**, prosek poena (bez DNP) i istorija ekipe sa tim igračem (koliko puta je biran i koliko pogođen). Pošto je uneta granica, prikazuje se i koliko je puta u tih 5 utakmica bio iznad nje. I ostali nizovi u aplikaciji (npr. „Poslednjih 10 tipova” na profilu) prikazuju se istim redosledom.

**BR-41 — Chat ekipe (P-26).** Aplikacija ima jedan zajednički chat (bez direktnih poruka) dostupan **samo prijavljenim članovima**; to je izuzetak od javnog pregleda (BR-35) — gost ne vidi ni poruke ni ko je online. Poruka ima autora, tekst (1–1000 znakova, bez slika i fajlova) i vreme slanja; ne može se menjati. Autor može da obriše svoju poruku, a admin bilo koju (brisanje tuđe poruke upisuje se u audit log). Poruke se čuvaju trajno. Član je **online** dok ima otvorenu aplikaciju (aktivna veza sa serverom), uz toleranciju od 30 s na kratke prekide; inače je offline i prikazuje se kada je poslednji put viđen. U meniju (i u naslovu kartice) se prikazuje broj nepročitanih poruka, a dok je aplikacija otvorena tuđa poruka se najavljuje kratkim zvukom, koji član može isključiti na svom uređaju. **Obaveštenja (P-28):** član može na svakom svom uređaju uključiti push obaveštenja; nova tuđa poruka (autor i početak teksta) tada stiže i kada je aplikacija zatvorena, osim ako član u tom trenutku gleda aplikaciju na nekom uređaju. Odjava sa uređaja isključuje njegova obaveštenja. Chat ne utiče ni na jedno pravilo igre.

**BR-42 — Neuplaćen tiket, napomena na kolu i upozorenje (P-27).**
1. Admin može zaključeno, kolo u toku ili razrešeno kolo označiti sa **„tiket nije uplaćen”**, uz obaveznu javnu napomenu (razlog). Takvo kolo **ne ulazi u bilans**: uplata i dobitak se računaju kao 0 (ukupno uloženo, dobitak, bilans, ROI, uplate člana, rekordi dobitka i kvote tiketa). Tipovi i ishod kola i dalje ulaze u statistiku pogodaka i blejma, jer su tipovi javno izabrani. Kolo sa neuplaćenim tiketom **ne menja nizove** (kao poništen tip, BR-20): ne vodi na hlađenje, ne pali i ne gasi vatricu. Oznaka se može ukloniti; izmene se upisuju u audit log.
2. Admin može svakom kolu dodati javnu **napomenu** (i bez oznake neuplaćenog tiketa).
3. **Upozorenje** (⚠️) je najblaža disciplinska mera (dopuna BR-37): bez posledica na tiket. Kada član dobije **drugo aktivno upozorenje**, sistem automatski izriče **opomenu** 🟨 i oba upozorenja postaju iskorišćena; ta opomena dalje podleže BR-37 (druga aktivna opomena = preskakanje kola). Upozorenja ne zastarevaju; poništavanje upozorenja koje je dovelo do opomene poništava i tu opomenu (i preskakanje kola do kog je ona dovela, ako još nije primenjeno), a ostala upozorenja ponovo postaju aktivna.
