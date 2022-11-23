Bevezetés a Polkadot multilánc hálózatába





Vízió: Web3.0
 
 
 








 
 
Kezdetek
 
A Polkadot lehetővé teszi, hogy több különálló, sztenderdizált blokklánc tudjon szimultán együttműködni, ezáltal képesek legyenek összehangoltan, gyorsan és biztonságosan tokeneket és bárminemű adatot megosztani egymással. Az e gondolat mögött álló filozófia az, ami az internetet is meghatározza: a technológiai sokféleség. Gondoljunk csak bele, hogy az internet hajnala óta hányféle totálisan különböző technológiának kellett képesnek lennie arra, hogy egymást megértve kommunikálhassanak egymással. Például a bluetooth-nak képesnek kell lennie arra, hogy egy mp4-es fájlt egy androidos telefonról átküldjünk egy másikm nem androidos telefonra. Ez a művelet a felhasználóknak mindössze pár másodpercbe telik manapság, azonban a különálló technológiáknak ezt a fajta átjárhatóságot, úgy kellett leküzdeniük, hogy mind-mind más fejlesztőtől és évből származnak, valamint teljesen eltérő programnyelveken és operációs rendszereken futnak.
 
A fenti problémákat megelőzően a Polkadot core-fejlesztői a technológiai sokféleség összehangolására létrehoztak egy egységes fejlesztői keretrendszert, a Substrate-t. Ebben a fejlesztői környezetben a fejlesztők percek alatt képesek komplett blokkláncokat létrehozni a blokklánc saját igényeit és felhasználási lehetőségeit szem előtt tartva. Ez az ötlet Dr. Gavin Wood, az Ethereum egykori CTO-ja és a Solidity programnyelv készítőjétől származik, aki látva az Ethereum skálázhatósági nehézségeit kivált Vitalik csapatából és megálmodta a Polkadotot.
 
 
A Polkadot indítása
 
A Polkadot blokklánc genezis blokkját 2020 májusában hagyták jóvá, az akkor még Proof of Authority konszenzusban működő csomópontok. Ekkor a láncot még a Web3 Foundation által működtetett validátorok tartották fent és a verzió frissítéseket is csak a SUDO kulcs segítségével hagyhatták jóvá a core-fejlesztők. Miután a láncot több verziófrissítés során kellőképpen felruházták azokkal a tulajdonságokkal, amelyek egy megfelelően decentralizált blokklánchoz szükségesek a Polkadot átállt a sajátos Nominated Proof of Stake konszenzus mechanizmusra, mellyel a blokklánc sorsa átkerült fejlesztők kezéből a felhasználók kezébe. Ekkorra már a láncon egy kifejezetten szofisztikált blokkláncon alapuló Governance-rendszer állt rendelkezésre, ahhoz, hogy a Polkadot jövőjét a felhasználók diktálhassák.
 
2021 őszén megkezdődött a Polkadot horizontális skálázásának időszaka, azaz a Parachainek összekötése a Relay chainnel. A Parachainek olyan Substrate alapú heterogén blokkláncok, amelyek mindaddig önnálló konszenzussal rendelkeznek, míg nem kapcsolják rá őket a Relay chainre. Nevük a ’’paralel’’ és a ’’chain’’ szóból áll össze, így kitalálható, hogy ezek a láncok egyszerre képesek párhuzamosan, egy időben működni és összedolgozni.
Az összekötés után a Parachainek részben a saját konszenzusukra, részben pedig a Polkadot konszenzusára támaszkodhatnak, tehát a Parachain már a kapcsolódás pillanatától kezdve élvezi a Polkadot kimagasló biztonságát. A Parachainek Layer1-es blokkláncok, amik között a Polkadot, mint közvetítő lánc alkot átjárhatóságot, tehát a Polkadot voltaképpen Layer0 láncnak felel meg. Fontos megjegyezni, hogy a közös konszenzus csak az átjárhatóságot és a biztonságot hivatott ellátni a Parachainek működésében, viszont mindegyik Parachain mind ökonómiájában, mind a Governance-rendszerében teljesen függetlenedik a Relay chaintől. Így a Parachain natív tokenjeinek tulajdonosai közvetlenül határozhatják meg az adott Parachain fejlesztési irányait annak önnálló Governance-rendszerében, hasonlóan egy DAO típusú DAPP-hoz.
 
 
A Parachainek, mint például a Moonbeam, az Acala, vagy az Interlay mind-mind egy ún. Parachain Slot Aukción vettek részt, azért, hogy ráköthessék őket a Relay chainre. Ezeknek a slotoknak limitált darabszáma van. Összesen 100 db slot, tehát 100 db Parachaint lehet rákötni a Polkadot Relay chainre. A slotok véges száma, illetve a Parachainek saját szuverén döntéshozatala miatt a fejlesztők úgy alkották meg a slotokat, hogy azon több Parachain is osztozhasson, ha szeretne. Ennek értelmében egy-egy Parachain képes bizonyos ideig lecsatlakozni a slotról és átadni a helyet egy másik Parachainnek.
Azonban ez még nem minden. A fejlesztők az olyan független Substrate alapú láncokra is gondoltak, amelyek nem szeretnének folyamatosan összeköttetésben lenni a Relay chainnel,  de mégis szükségük lenne olykor a Relay chainen keresztül kapcsolatba lépni valamelyik Parachainnel. Erre az eshetőségre hozták létre a Parathread-eket, amelyek mindössze egy-egy blokk erejéig lépnek kapcsolatba a Relay chainnel adatmegosztás, token vagy NFT továbbítás céljából, majd lekapcsolódnak a Relay chainről és folytatják független életüket. Parathreadből akár 10.000 db is lehet, így a lehetőségek végtelen tárháza nyílhat meg a Polkadot ökoszisztémán kívül és belül egyaránt. Ezenfelül más technológiájú és saját konszenzussal működő blokkláncok esetében, mint az Ethereum, a Bitcoin, vagy a Cosmos is képes a Polkadot kapcsolatot létesíteni a Bridgekkel.
 
 
XCM: a Parachainek közös nyelve
 
A fejlesztők meggyőződése, hogy egyetlen blokklánc nem láthat el többszáz, vagy akár többezer alkalmazási területet, a pénzügyektől kezdve a robotikán és az adattároláson át egészen a közösségi média platformokig. Ebben az elgondolásban tehát az a leglogikusabb, ha alkalmazás-specifikus blokkláncokat hozunk létre, amelyeknek a paramétereit az adott célnak rendelik alá. Most már sejtheted, hogy a Parachainek pont ezt a sorsot hivatottak beteljesíteni.
 
A Polkadot elsődleges célja összekötni és egy konszenzus réteg alá venni a Substrate alapú Parachaineket, Parathreadeket, illetve egyéb más technológiájú blokkláncokat. Ahhoz, hogy a Polkadot és a rákapcsolt láncok egy élő, lüktető ökoszisztémában legyenek képesek tokeneket és adatokat, megosztani egymással szükségük van egy közös nyelvre. Ebből a célból alkotta meg a Polkadot a crypto-ipar első láncok közötti üzenetküldési rendszerét, a Cross-Consensus Communication (XCM) formátumot. Ez a sztenderdizált, minden Parachain és Parathread számára világosan érthető formátum lehetővé teszi, hogy a Parachainek üzeneteket és parancsokat küldjenek egymásnak, amennyiben a résztvevő láncok között már létrejöttek a XCM csatornák. A Parachainek láncon alapuló szavazás útján nyithatják meg, vagy zárhatják le egymással ezeket a XCM csatornákat. Mivel a Relay chainre kapcsolt Parachainek konszenzus rétege egy és ugyanaz, így 100%-os megbízhatósággal képes a Polkadot garantálni az üzenetkézbesítések helyességét, mindaddig amíg a Parachainek és a Relay chain blokkokat állítanak elő. Ezzel a technológiával a felhasználók képesek „A” Parachainről „B” Parachainre tokeneket küldeni egymásnak úgy, hogy nincsenek kitéve az eddigiekben megszokott blokkláncok között kiépült hidak veszélyeinek. Ezenfelül a XCM technológia révén a lehetőségek végtelen tárháza nyílhat meg a fejlesztőknek, melyek által a későbbiekben a felhasználóknak lehetőségük lesz akár több parancsot is elindítani egyetlen gombnyomással. Például elutalhatunk iBTC (becsomagolt Bitcoin Polkadoton) tokeneket az Acala Parachainről a Moonbeam Parachain egyik dappjára, amit egyből be is helyezünk egy liquidity poolba az Astar Parachain okosszerződéseit kihasználva.
 


Validátorok, Nominátorok, Collatorok
 
 
 
 
 
 
 
 
 
DOT token
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
Forkless  frissítések
 
Az indulás óta számos verzió frissítés valósult meg a láncon, melyekkel a Polkadot és annak ökoszisztémája a legnagyobb fejlesztői bázissal rendelkezik az Ethereum után a Messari jelentései szerint. Nem véletlenül ért el a Polkadot ekkora támogatottságot a fejlesztőktől, hiszen a Substrate moduláris architektúrája és a Rust programnyelv gyors és megbízható jellege olyan mértékű rugalmasságot és egyszerű programozhatóságot ad a kezükbe, amelyekkel más blokkláncok esetében nem találkozhatnak. Mindezek mellett a Substrate-ben írt láncok a verzió frissítések során nem követelnek meg hard- és soft-forkokat, mivel lehetőség van folyamatosan, vagy akár szimultán is a blokklánc egy-egy modulját érintve frissíteni a Run-time-ot. Tehát a fejlesztőknek nem kell hónapokat, vagy éveket várniuk arra, hogy egy-egy hard-fork végbemenjen, mint az Ethereum és egyéb láncok esetében. Egy Substrate alapú lánc Run-time frissítésekor mindössze csak egy kormányzási javaslatot kell benyújtania egy fejlesztőnek a Governance-rendszeren keresztül és ha azt a blokklánc működésében érdekelt felek „Igennel” elfogadják akkor automatikusan bekövetkezik az adott modulnak a frissítése. Így a Substrate alapú láncok jóval könnyebbe, gyakrabban és gyorsabban frissíthetőek le, mint azok a láncok esetében, ahol még hard forkok keretében történnek a frissítések. A Forkless-frissítéseknek köszönhetően a lánc kettészakítása sem lehetséges, ezáltal nem következhet be hasonló eset, mint a Bitcoin Gold, vagy az Ethereum Classic esetében.
 
 
Játsz a káosszal: Kusama
 
Mint ahogyan minden blokkláncnak, így a Polkadotnak is vannak teszthálózatai, ahol a fejlesztők kísérletezhetnek, futtathatják félig kész kódjaikat és csiszolhatják azokat. A Polkadot két fő teszthálózata a Rococo és a Westend. Azonban a Polkadot rendelkezik egy teszthálózattal, amelyet élesben, valós gazdasági körülmények között tesztelnek. Ez a Kusama.
 
A Kusama blokkláncot a Polkadot kanári hálózataként aposztrofálják. Ez annyit jelent, hogy minden nemű fejlesztés a Rococo és a Westend teszthálózat után a Kusamán lát napvilágot.
Így mindaz, amit az eddigiekben olvashattál a Polkadotról az ugyanúgy érvényes a Kusamára, hiszen a frissítéseket először mindig a Kusamán vezetik be. A Kusama kódbázisa csaknem majdnem ugyanaz, mint a Polkadoté, mindössze a két blokklánc időbeli ütemezésében vannak különbségek. A Kusamán is 100 Parachain képes együttműködni, melyek mindegyikének van másik megfelelője Polkadoton. Például a már említett Polkadotra kapcsolt Moonbeam Kusama oldali megfelelője a Moonriver, vagy az Acala Kusama oldali megfelelője a Carura.
 
Minden kód, amely a Polkadoton és annak Parachainjein található az általános teszthálózatok és a Kusamán történő optimalizálások után kerül oda, ezáltal kimagaslóan megbízható biztonságot tudhat magáénak a Polkadot és annak ökoszisztémája.
 
 
 
Polkadot vs. Ethereum2.0 vs. Cosmos
 
A Polkadot tehát élen jár a különböző blokkláncok közötti átjárhatóság kialakításában, mindezt nagyon gyors, skálázható és egyúttal megbízható keretek között. A Parachainekhez hasonló szétosztott struktúrát szeretne Vitalik Buterin és fejlesztői csapata bevezetni az Ethereum 2.0 Merge fázisa után a Sharding bevezetésével. Gyakorlatilag az Ethereum egyes shardjai felelnének meg a Polkadot Parachain-jeinek. Az Ethereum Beacon Chain pedig a Polkadot Relay chain-jének. Míg a Polkadot 100 Parachaint képes kezelni, valamint 10.000 Parathreadet és megannyi Bridget, addig az Ethereum csak 64 Shardot fog tudni kezelni a tervek szerint. Az Eth2.0 a Sharding bevezetésével azonban még nem oldotta meg a skálázhatósági problémákat. Ezt a Zero-Knowledge technológiákkal próbálják meg kiküszöbölni, de ezek még sajnos gyerekcipőben járnak.
 
A Polkadothoz leginkább hasonlító blokklánc projekt a Cosmos és annak mellékláncai. A Cosmos is rendelkezik olyan fejlesztői keretrendszerrel, mint a Polkadoton a Substrate. Ez a Cosmos esetében a Tendermint, mely által szintén komplett blokkláncokat lehet létrehozni. Ilyen Tenderminten alapuló blokklánc többek között a Cronos, a Binance Smart Chain vagy a Terra. Alapvetően ez a technológia is támogatja a láncok közötti tokenek küldését, azonban csak hidakon keresztül, melyek sérülékenyek és sokszor támaszkodnak harmadik félre. A Tendermint alapú blokkláncok nem képesek üzeneteket, parancsokat, vagy egyéb adatot közvetíteni egymás felé, hiszen mindegyik blokklánc saját konszenzus réteggel rendelkezik, függetlenek a Cosmostól. Így az átjárhatóság a Cosmos mellékláncai között csak részben megoldott.
 
 
 
 
 
 
a.	Web3
b.	NPoS
c. 	Paraobjects
                                                    	i. 	Parachains
                                                  	ii. 	Parathreads
                                                 	iii. 	Bridges
d.	Parachain aukciók
e.	Substrate
f.  	Interoperabilitás: XCM
g.	Shared security
h.	Governance
i.  	Forkless upgrades
j.  	Kusama: Polkadot kanári madara
 

