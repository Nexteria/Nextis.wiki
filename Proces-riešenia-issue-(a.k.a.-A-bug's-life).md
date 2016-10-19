# Fáza 1: Identifikácia issue (bug alebo feature)

1. **Tester** objaví chybu alebo požiadavku a vytvorí pre ňu **issue** s výstižným názvom v githube.
2. **Tester** môže k čerstvo vytvorenému issue priradiť jednu alebo viac **labels**, ktoré bližšie popisujú dôležitosť a vlastnosti issue a pridá nejaký popis ak je treba.
3. Ak je issue extra súrny, **tester** oznámi túto skutočnosť v slack kanáli **test-critical** na, to aby o tom informoval **koordinátorov** a **developerov**. Ak live servre horia, nevahajte kludne aj volať ľubovolnému **koordinátorovi** prípadne **developerovi**.

# Fáza 2: Priradenie riešiteľa

1. **Koordinátor** si zvolí **issue** a **developera**, ktorý ho má riešiť a túto voľbu potvrdí tým, že daného **developera** assignne do **issue** a presunie do stĺpca _TODO_ v **github projekte**.

> Tento krok môže vykonať aj iniciatívny **developer**, pričom priradí **issue** sebe. Preferuje sa, aby developer vyberal issues s _vysokou prioritou_.

2. **Koordinátor** túto skutočnosť oznámi na slack kanáli **dev-notify**.
3. Ak má **developer** výhrady voči danej volbe (napr. že nestíha v najbližšiu dobu sa tomu venovať), napíše o tom **koordinátorovi**, ktorý mu danú issue pridelil.

# Fáza 3: Implementácia riešenia

1. **Developer** naznačí **koordinátorom**, že na tasku začal pracovať tým, že napíše do kanála **dev-notify**.
2. **Developer** príslušnú issue presunie do stĺpca _In Progress_ v **github projekte**.
2. **Developer** vytvorí vo svojom git repozitári novú **feature branch**, do ktorej sa checkoutne.
3. **Developer** si vyvíja riešenie, zbiehava si vlastné automatizované a manuálne testy, commituje si, kým nie je so svojim dielom spokojný.
4. **Developer** pushne svoju **feature branch** do remote repozitára.
5. Keď budú automatizované testy, **developer** si nájde čas kedy bude **testovací server** volný. Následne nasadí svoju branch na tento server nasadí a spustí spomínané testy naň (prípadne skúsi sám nejaké manuálne). Ak sú úspešné pokračuje do ďalšej fázi, inak sa proces vracia do 3. kroku 3. fázy.
6. **Developer** príslušnú issue presunie do stĺpca _Testing_ v **github projekte**.

# Fáza 4: Testovanie riešenia

1. **Developer**, ktorý riešenie vytvoril si dohodne rande s ľubovolným **testerom**, čo je poruke.
2. V čase rande **developer** nasadí svoju **branch** do nejakej inštancie **testovacieho servera** (zatial jedna, možno ich bude viac). Ak je počet _párikov_ práve čakajúcich na rande vyšší než je počet voľných **testovacích serverov** odporúčame konflikt vyriešiť turnajom "kameň-papier-nožnice cez telefón", a určiť si tak poradie.
3. **Tester** riešenie otestuje, pričom sa zameriava na issue, ktoré aktuálne riešenie malo riešiť. Následne skontroluje stabilitu zvyšku systému (proste, či sa omylom niečo iné nedobabralo popri riešení).
4. Ak je rande úspešné **tester** sa podpíše pod issue v **github projekte** tým, že sa assignne na príslušný issue.
5. Ak sa nájde chyba **developer**:
  1. napíšu o tom v slack kanáli **dev-notify**
  2. odstránia všetkých assignnutých testerov z príslušného issue v **github projekte**
  3. kartiču v **github projekte** presunú do stĺpca _In Progress_
  4. proces sa vracia do 3. kroku 3. fázy.
6. Ak má issue vplyv na UX, preferuje sa aby si developer túto fázu zopakoval s niekoľkými **testermi**, čo majú po ruke rôzne zariadenia a platformy. Čím viac testeris tym viac kvalitas.
7. **Developer** príslušnú issue presunie do stĺpca _Code review_ v **github projekte**.
8. **Developer** naznačí **koordinátorom**, že task dokončil **dev-notify**.
9. **Developer** vytvorí v githube **pull-request** zo svojej branch do **master** branch.

# Fáza 5: Code review riešenia

1. **Koordinátor** buď osobne skontroluje daný **pull-request** alebo na to určí **developera**, pre účely tejto fáze sa takto tento člen tímu (či už **koordinátor** alebo **developer**) stáva **kontrolorom**. **Kontrolor** vždy musí byť iný člen tím, než je pôvodný **developer** riešenia.
2. Ak **kontrolor** nie je spokojný s riešením, svoje výhrady si vyrieši s pôvodným **developerom** osobne (napr. cez private chat v slacku).
3. Ak sa **kontrolor** a **developer** zhodnú na potrebných zmenách:
  1. napíšu o tom v slack kanáli **dev-notify**
  2. odstránia všetkých assignnutých testerov z príslušného issue v **github projekte**
  3. kartiču v **github projekte** presunú do stĺpca _In Progress_
  4. proces sa vracia do 3. kroku 3. fázy.
4. V opačnom prípade sa **pull-request** akceptuje, čím sa mergne do **master** branach-e.
5. **Kontrolor** túto skutočnosť oznámi do slack kanálu **dev-notify**.
6. **Kontrolor** príslušnú issue presunie do stĺpca _Done_ v **github projekte**.

# Fáza 6: Nasadenie riešenia

**Koordinátor** alebo iný člen tímu, čo si na to verí spustí automatizovaný deployment na **produkčnom serveri**.