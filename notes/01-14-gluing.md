# 1.14. Lokális potenciálok összeragasztása

## Lemma és bizonyítás

Legyen $U=U_1\cup U_2$, a két halmaz nyílt, a metszet összefüggő. Tegyük fel, hogy $\omega|_{U_i}=df_i$. A metszeten $d(f_1-f_2)=0$, így az 1.1–1.3. eredmények szerint $f_1-f_2=C$ konstans. Az $f_2+C$ potenciál a metszeten egyezik $f_1$-gyel, és deriváltja változatlan. E két függvényből jól definiált sima globális potenciál lesz. Üres metszet esetén közvetlenül egyesíthetjük őket.

A lokális konstansságról szóló első gyakorlat itt kap szerepet. A probléma nem maga a ragasztás, hanem az egyező lokális megoldások előállítása.

## Ellenpélda: a metszet két komponense

A kilyukasztott síkot fedjük le a negatív, illetve pozitív x-félegyenes nélkül vett síkkal. A szögforma lokális potenciáljai $f_1=\arg_{(-\pi,\pi)}$ és $f_2=\arg_{(0,2\pi)}$. A felső félsíkon $f_2-f_1=0$, az alsón $f_2-f_1=2\pi$. Egyetlen konstans eltolás nem szüntetheti meg mindkettőt. A két eltérés különbsége invariáns; a pozitív kör integrálja is $2\pi$.

Ha a tartományok maguk nem összefüggőek, komponensenként külön korrekció megengedett; ezért a nem összefüggő metszet önmagában nem bizonyít akadályt.

## Több tartomány: Čech-kociklus

Legyen $U=\bigcup_iU_i$, minden $U_i$-n $df_i=\omega$. A metszeteken $c_{ij}=f_j-f_i$ lokálisan konstans. A hármas metszeteken
$$
c_{ij}+c_{jk}-c_{ik}=0.
$$
Ha $f_i$-t $f_i+a_i$-re cseréljük, ahol $a_i$ lokálisan konstans, az új eltérés $c_{ij}+a_j-a_i$. A ragasztás pontos feltétele, hogy az eltérés ilyen korrekcióval eltüntethető legyen.

Összefüggő tagok és metszetek mellett ez közönséges lineáris egyenletrendszer. A lefedés gráfjának csúcsai a tartományok, élei az átfedések. Fa esetén a konstansokat sorban meghatározhatjuk. Ciklusnál az előjeles összegnek nullának kell lennie.

Példa: három tartomány, páronkénti átfedés, hármas metszet nélkül. Ha $c_{12}=2$, $c_{23}=3$, $c_{31}=1$, akkor az összeg 6, amely semmilyen csúcsbeli eltolással nem változik. $a_1=0,a_2=-2,a_3=-5$ mellett az első két eltérés eltűnik, a harmadik 6 marad.

A hármas metszetek további feltételeket adnak: ezért a gráf helyett a lefedés idegét (nerve) használjuk, melyben minden nem üres véges közös metszet egy szimplexnek felel meg. Jó lefedés esetén (minden nem üres véges metszet kontraktibilis) az ideg homotópiatípusa megegyezik a térével.

A különbségoperátorok:
$$
(\delta a)_{ij}=a_j-a_i,\qquad
(\delta c)_{ijk}=c_{jk}-c_{ik}+c_{ij}.
$$
Közvetlen behelyettesítéssel $\delta^2=0$. A ragasztási akadály osztálya a $\ker\delta_1/\operatorname{im}\delta_0$ faktorban található. A rögzített lefedés Čech-komplexusában az együtthatók a metszeteken lokálisan konstans függvények. Jó lefedés esetén ez a számítás a tér valós együtthatós kohomológiáját adja; általánosan finomításokkal jutunk a Čech-kohomológiához.

## Mayer–Vietoris

A de Rham-kohomológia hosszú egzakt sorozatának releváns része:
$$
H^0(U)\to H^0(U_1)\oplus H^0(U_2)\to H^0(U_1\cap U_2)
\xrightarrow{\delta} H^1(U)\to H^1(U_1)\oplus H^1(U_2)\to H^1(U_1\cap U_2).
$$
A lemma abból következik, hogy összefüggő, nem üres metszet esetén a konstansok restrikciókülönbsége szürjektív, így a következő összekötő leképezés nulla, és a $H^1(U)$-ból a két tag kohomológiájába vezető leképezés injektív.

A kilyukasztott sík két bevágott síkján $H^1=0$, míg a metszet két komponensű. A különbségleképezés $(a,b)\mapsto(b-a,b-a)$ képtere a diagonális altér, ezért
$$
H^1(U)\cong\mathbb R^2/\{(c,c):c\in\mathbb R\}\cong\mathbb R.
$$
A kohomológia egyetlen vonalintegrál kiszámítása nélkül is meghatározható.

## Nyalábok

Egy nyaláb minden nyílt $V$-hez lokális objektumokat rendel, restrikciókkal. Ha az objektumok az átfedéseken egyeznek, egyértelműen ragaszthatók. Ez nem garantálja kompatibilis megoldások létezését.

A potenciálprobléma nyalábszinten:
$$
0\to\underline{\mathbb R}\to\mathcal C^\infty\xrightarrow{d}\mathcal Z^1\to0.
$$
Itt a konstans nyaláb szekciói lokálisan konstans függvények, $\mathcal Z^1$ a zárt 1-formák nyalábja. A Poincaré-lemma miatt a sorozat lokálisan egzakt. Globális szekciókra áttérve a szürjektivitás elveszhet; az akadályt a nyalábkohomológia méri. Sima sokaságon a sima függvények nyalábja finom, így első kohomológiája eltűnik, és a fenti sorozatból megkapjuk a de Rham első kohomológiájának kapcsolatát a konstans nyaláb kohomológiájával.

A gondolat folytatódik a komplex logaritmus ágainál, fibrumnyalábok átmeneti függvényeinél, algebrai geometriai sémák ragasztásánál és a fizikai gauge-elméletek lokális potenciáljainál. A mágneses monopólus modelljében például a zárt 2-forma lokális 1-forma-potenciáljai nem feltétlenül egyesíthetők globális potenciállá.

További olvasmány: Raoul Bott és Loring W. Tu, *Differential Forms in Algebraic Topology*, különösen a Čech–de Rham-komplexusról szóló rész.

A lényeg: a kohomológia a lokális megoldhatóság és a globális megoldhatóság közötti eltérést képes algebrailag mérni. Nem minden ragasztási probléma ugyanilyen lineáris, de ez az alapmodell.
