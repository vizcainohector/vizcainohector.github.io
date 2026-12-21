---
layout: page
title: markatze-lengoaia
---
# Webgunea dokumentazioa

## Webgunearen orrialdeak

Gure webguneak filmak eta serieak ikusteko erabiltzen da. Webgunea 4 pagina ditu bakoitzak menua bat footer bat eta orri bakoitzaren informazioa azaltzen da.

- Sarrera: Harpidetzeko informazioa eta plan desberdinak agertzen da, film edo serie batzuk alokatzeko informazioa agertzen da eta film apigarri batzuk agertzen dira.

- Pelikulak: Akzioko filmak, adin guztientzako filmak eta beldurrezko fimlak agertzen dira.

- Serieak: Akzioko serieak, adin guztientzako serieak eta beldurrzko seriak azaltzen dira.

- Gai sozialak: gai sozialei buruzko filmak eta serieak agertzen dira, bakoitzak balorazio taula batekin

### Hasierako orrialdea
![Hasierako orrialdea](markatz-lengoaia-argazkiak/index_pagina.png)

### Filmak
![Filmen orrialdea](markatz-lengoaia-argazkiak/peikulak_pagina.png)

### Telesailak
![Telesailen orrialdea](markatz-lengoaia-argazkiak/serieen_pagina.png)

### Gai sozialak
![Gai sozialei buruzko orrialdea](markatz-lengoaia-argazkiak/gai_soziale_pagina.png)

## 2. HTML
HTML erabili da orrialdeen egitura sortzeko. Izenburuak, menuak, estekak, irudiak etab erabili dira.

### Izenburuak
Html-an tamain dezberdinetako izenburuak jarri ditugu atal bakoitzak ondo bereizteko.

![tituloa](markatz-lengoaia-argazkiak/tituloa.png)
![H1](markatz-lengoaia-argazkiak/h1.png)
![H2](markatz-lengoaia-argazkiak/h2.png)

### Header, main eta footer
Html bateko 3 atal nagusiak dira eta gure html-an jarri ditugu estruktura mantentzeko 

![header](markatz-lengoaia-argazkiak/menua.png)
![main](markatz-lengoaia-argazkiak/main.png)
![Footer-a](markatz-lengoaia-argazkiak/footer.png)

### barneko estekak eta kanpoko estekak
Barneko estekar erabili ditugu web orriko orri batetik bestera salto egiteko, kanpoko estekar erabili ditugu bestelako web orrietra eramateko, adibidez: rottentomatoes

![Barneko estekak](markatz-lengoaia-argazkiak/barneko_linkak.png)
![Kanpoko estekak](markatz-lengoaia-argazkiak/kanpoko_linkak.png)

### Irudiak eta taulak
irudiak erabili ditugu filmen kartelera azaltzeko, taulak erabili ditugu film eta serie batzuen notak jartzeko

![HTML irudiak](markatz-lengoaia-argazkiak/irudiak_html.png)
![Taula](markatz-lengoaia-argazkiak/tabla.png)

## 3. CSS diseinua

CSS erabili da koloreak, letra-tipoa, ertzak, elementuen kokapena zehazteko etab egiteko.

### Letra mota eta fondoa 
Erabaki dugu letra, arial izatea, kolorea beltza eta 20pixeleko tamaina eukitzea. Background-a 2 kortina dira eskuman eta ezkerran, zine areto bat itxura emateko.

![Letra eta fondoa](markatz-lengoaia-argazkiak/letra_eta_fondoa.png)

### Border eta botoi itxurako elementuak
Gure "botoiak" harpidatzeko eta alokatzeko karratuak dira, botoi itxura gehiago emateko, border radius erabili dugu ertzak borobilak izateko eta beste elementu batzuetan border-a kolore oria jarri dugu.

![Border](markatz-lengoaia-argazkiak/border.png)
![Botoien itxura](markatz-lengoaia-argazkiak/botoi_itxura.png)

### Felxbox (diplay, flex eta flex wrap)
Display flex, elementu batzuk ilara batean jartzeko erabiltzen da. Asko erabili dugu, adibidez: peliklen argazkiak jarzteko edo harpidetzko botoiak jartzeko.

Flex-wrap, flex dauden elementuak ez direnean kabitzen ilara batean, hurrengo ilara batera pasatzen ditu. Flex wrap erabili dugu mugikorran web orria ondo ikusteko.

![Flexbox](markatz-lengoaia-argazkiak/flex.png)

### mugikorra
Display flex eta flex wrap erabiliz web orria mugikorran itxura polita du.

![mugikorretik ikusi](markatz-lengoaia-argazkiak/mugikorra1.jpg)
![mugikorretik ikusi](markatz-lengoaia-argazkiak/mugikorra2.jpg)

## 4. JavaScript

JavaScript erabili da harpidetza eta alokairu aukeretan erabiltzaileari galderak egiteko eta mezuak erakusteko.

### Harpidetza
Arpidetza bat aukeratzen duzu, depende ze harpidetza klikatu duzun plan bat edo beste bat eukiko duzu. Ondoren lehio batean galdetuko dizu zenbateko hilbateko harpidetza nahai duzu, zenbaki bat jarri ondoren biderketa bat egingo du eta prezioa emango dizu.

Bestelako karaktere bat edo 0 jarriz gero alert bat agertuko da eskatzen karaktere egoki bat jartzeko.

![Harpidetza kodea](markatz-lengoaia-argazkiak/harpidatzeko_script.png)
![Harpidetza alerta](markatz-lengoaia-argazkiak/harpidatzeko_alert.png)

### Alokairua
Alokairu botoia sakatuz gero lehio bat zabalduko da eskatzen 1 (film) edo 2 (serie) zenbakia sakatzeko, zenbaki ohiek sakatuz gero, galdetuko dizu zenbat film edo serie nahai dituzun alokatu, zenbaki bat jarri ondoren kalkulatuko dizu alokairuaren prezioa. Filamk eta serieak kalkulatzeko formula dezberdinak erabiltzen ditu.

Bestelako karaktzere bat edo 0 jarriz gero alert bat agertuko da eskatzen karkatere egoki bat jartzeko.
![Alokairu kodea](markatz-lengoaia-argazkiak/alokatzeko_script.png)
![Alokairu alerta](markatz-lengoaia-argazkiak/alokatzeko_alert.png)
