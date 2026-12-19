# 2a – Szögfüggvények és forgásszámok (2.1–2.4)

2026. december 15. – a beszélgetések szerkesztett jegyzete.

## Miért definiáljuk újra a szöget?

Nem a geometriai szög fogalma változik meg, hanem a szög folytonos követése egy adott út mentén. A pillanatnyi irányszög csak $2\pi$ többszöröse erejéig meghatározott; a felhalmozott szög nyilvántartja a teljes fordulatokat is. A főérték ($-\pi<\vartheta\le\pi$) átugrik a negatív x-tengely átlépésekor, a folytonosan követett szög viszont nem.

Legyen $\gamma(t)=(x(t),y(t))$ egy sima, origót elkerülő út az $[a,b]$ intervallumon. Ekkor $r(t)=\sqrt{x(t)^2+y(t)^2}>0$, és a cél

$$
\gamma(t)=r(t)(\cos\vartheta(t),\sin\vartheta(t)).
$$

### Geometriai motiváció: előjeles ívhossz

Vetítsük a görbét radiálisan az egységkörre: $u(t)=\gamma(t)/r(t)$. Az azon megtett **előjeles** ívhossz éppen a teljes szögváltozás. Pozitív forgásnál hozzáadunk, negatívnál kivonunk, sugárirányú mozgásnál nem változik. Nem a közönséges, nemnegatív ívhosszról van szó; az oda-vissza mozgásnak ki kell oltania önmagát.

Fulton konstrukciója ennek az analitikus megfogalmazása. Az egységnyi érintővektor $e_\vartheta=(-y,x)/r$, így a sebesség érintőirányú komponense

$$
v_\vartheta=\gamma'\cdot e_\vartheta=\frac{xy'-yx'}r=r\vartheta'.
$$

Ebből

$$
h(t)=\vartheta'(t)=\frac{xy'-yx'}{x^2+y^2}.
$$

Ez nem bonyolult differenciálegyenlet: a jobb oldal független az ismeretlen függvénytől, egyszerűen integráljuk. Válasszunk az indulási iránynak megfelelő $\vartheta_a$ értéket:

$$
\vartheta(t)=\vartheta_a+\int_a^t h(s)\,ds
=\vartheta_a+\int_{\gamma|_{[a,t]}}\omega_\vartheta,
\qquad
\omega_\vartheta=\frac{-y\,dx+x\,dy}{x^2+y^2}.
$$

Itt kapcsolódik össze a két fejezet: az első fejezet szögformája globálisan nem egzakt a kilyukasztott síkon, de az intervallumra visszahúzva van globális primitívje. A sík azonos pontjához az út különböző paraméterértékei tartozhatnak.

## 2.2. állítás – rövid komplex bizonyítás

Legyen $z=x+iy$, $r=|z|$, $u=z/r$. Mivel $|u|=1$, a közvetlen deriválás

$$
\frac{u'}u=\frac{z'}z-\frac{r'}r=i\,h(t)
$$

azonosságot adja: a valós rész éppen $r'/r$, a képzetes rész $h$. Az integrállal definiált $\vartheta$ deriváltja $h$, tehát

$$
(ue^{-i\vartheta})'=0.
$$

A kezdeti feltétellel $u(a)e^{-i\vartheta_a}=1$. Így $u=e^{i\vartheta}$, azaz $z=re^{i\vartheta}$. Ez bizonyítja a polárkoordinátás felírást. A simaság következik az eredeti út simaságából és a nevező pozitivitásából. Nincs szükség általános differenciálegyenlet-egzisztenciatételre.

## A kezdeti szög megválasztásának függetlensége

Ha ugyanazt a görbét két megfelelő kezdeti értékkel követjük, azok különbsége $2m\pi$, $m\in\mathbb Z$. Mindkét szögfüggvény deriváltja ugyanaz, így a különbségük végig ugyanaz a konstans. A teljes szögváltozás független a kezdeti ágtól:

$$
\widetilde\vartheta(b)-\widetilde\vartheta(a)=\vartheta(b)-\vartheta(a).
$$

Ez az első fejezetből ismert, additív konstans erejéig egyértelmű potenciálfüggvényekre emlékeztet.

Szakaszonként sima utakra a konstrukció úgy terjed ki, hogy minden következő szakasz kezdeti szöge az előző szakasz végszöge. A szög folytonos marad; a szögváltozások összege teleszkopikus.

## 2.4. állítás – a forgásszám egész

A definíció:

$$
W(\gamma,0)=\frac1{2\pi}\int_\gamma\omega_\vartheta
=\frac{\vartheta(b)-\vartheta(a)}{2\pi}.
$$

Ha $\gamma$ zárt, azaz $\gamma(a)=\gamma(b)$, akkor $r(a)=r(b)>0$, és

$$
e^{i\vartheta(b)}=e^{i\vartheta(a)}
\quad\Longrightarrow\quad
e^{i(\vartheta(b)-\vartheta(a))}=1.
$$

Mivel a komplex exponenciális képzetes tengelyre vett magja $2\pi i\mathbb Z$, következik, hogy $\vartheta(b)-\vartheta(a)=2k\pi$, $k\in\mathbb Z$. Ennélfogva $W(\gamma,0)=k\in\mathbb Z$. Kész.

A bizonyítás nem követeli meg, hogy a görbe egyszerű legyen, így önmetszés és visszafordulás is megengedett. A zártság lényeges: például egy pozitívan bejárt negyedkör forgásszáma $1/4$. Másfelől az origó elkerülése is lényeges, mert ott nem definiált a szögforma.

## A jelentőség: folytonos analízisből diszkrét invariáns

Egy bonyolult zárt görbéhez a valós értékű integrál egy egész számot rendel. Ha $\gamma$ folytonosan deformálható úgy, hogy mindvégig zárt marad és elkerüli az origót, a forgásszám nem változhat. Az első fejezet lokális primitívekkel meghatározott integrálja már biztosítja a homotópiainvarianciát. Másik szemléletes indok: ha igazoltuk a forgásszám folytonos függését a deformációs paramétertől, akkor az egész értékű függvénynek az összefüggő paraméterintervallumon konstansnak kell lennie. Pusztán a 2.4. állításból, a folytonosság igazolása nélkül, még nem következik a homotópiainvariancia.

Az első fejezetben az origó mint lyuk a szögforma nem egzaktságát okozta; itt ugyanezt az akadályt egész számokkal mérjük. Egy kör pozitív irányú egyszeri bejárása $+1$, negatív irányú egyszeri bejárása $-1$, oda-vissza bejárása $0$. Az egymást követő utak forgásszámai összeadódnak, a visszafelé bejárás megfordítja az előjelet.

### Előretekintés: fedőterek és fundamentális csoport

A $p:\mathbb R\to S^1$, $p(\vartheta)=e^{i\vartheta}$ fedőleképezés. Egy körön futó út és a kiinduló szög megadásával egyértelműen meghatározott a felemelt út $\vartheta(t)$ a valós egyenesen. Zárt út esetén a két végpont ugyanannak a körbeli pontnak a különböző (vagy azonos) ősképei, így különbségük $2\pi$ egész többszöröse.

Az általános útemelési tétel folytonos utakra is igaz, akkor is, ha a vetületnek nincs véges ívhossza. Ez vezet el később ahhoz, hogy $\pi_1(S^1)\cong\mathbb Z$; a 2.4. állítás önmagában még nem bizonyítja ezt az izomorfizmust.


## 2.5–2.6. A forgásszám további bizonyítása és minden egész érték megvalósítása

Az 1.16. szerint osszuk fel a zárt utat lokális szögágakkal rendelkező darabokra, végpontjaik $P_i$, $P_n=P_0$. Ciklikus indexeléssel

$$
\oint_\gamma\omega_\vartheta
=\sum_i [\vartheta_i(P_i)-\vartheta_{i+1}(P_i)].
$$

Mindegyik tag $2\pi$ egész többszöröse, hiszen ugyanahhoz a ponthoz tartozó két valódi szögérték különbsége. Ez alternatív bizonyítás a 2.4. állításra; folytonos utakra is működik a lokális primitívekkel definiált integrállal. A ragasztási konstansok itt diszkrétek, és a periódus a ciklikus illesztési eltérés. Kapcsolat a Čech-kociklusokkal.

A $\gamma(t)=(k\cos nt,k\sin nt)$, $k>0$, $t\in[0,2\pi]$ esetén $\vartheta(t)=nt$, ezért $W=n$. Minden egész megvalósítható, a sugár lényegtelen.

## 2.7. A polárkoordináta-leképezés és útemelés

Legyen $\widetilde X=(0,\infty)\times\mathbb R$, $X=\mathbb R^2\setminus\{0\}$, $p(r,\vartheta)=(r\cos\vartheta,r\sin\vartheta)$. A 2.2. állítás szerint a megadott kezdőpont fölött $\widetilde\gamma=(r,\vartheta)$ egyértelmű sima emelés, $p\circ\widetilde\gamma=\gamma$. Az egyértelműség pusztán topológiai: a két szög különbsége folytonos és $2\pi\mathbb Z$-értékű, ezért konstans; azonos kezdőpont esetén nulla.

A fedőtér diffeomorf a síkkal a $(r,\vartheta)\mapsto(\log r,\vartheta)$ leképezéssel. A szögforma visszahúzása $p^*\omega_\vartheta=d\vartheta$, mert $x\,dy-y\,dx=r^2d\vartheta$. A nem egzakt forma tehát a fedőtérben egzakt lesz. Nem bijektív koordinátacseréről van szó: a teret tekerjük ki. A $(r\cos\vartheta,r\sin\vartheta,\vartheta)$ fél-csavarfelület a fedőtér háromdimenziós modellje. A zárt alaptérbeli út emelésének végpontja a kiindulóhoz képest $2\pi W$-vel eltolódik a szögkoordinátában.

Előretekintés: azonos bázispontú és forgásszámú hurkok azonos emelési kezdő- és végponttal rendelkeznek. A konvex fedőtérben a két emelés lineárisan interpolálható, majd $p$-vel levetítve bázispont-rögzítő homotópiát kapunk. A homotópiainvarianciával, a minden egész érték megvalósításával és az összefűzés additivitásával ez bizonyítja $\pi_1(X)\cong\mathbb Z$-t, amint az emelést és a homotópiainvarianciát minden folytonos útra igazoltuk.

## 2.8. A fél-csavarfelületek összefüggősége

A $y\cos z=x\sin z$ egyenletből polárkoordinátákkal $\sin(\vartheta-z)=0$. A z-tengely eltávolítása után két rész marad: $(\pm r\cos z,\pm r\sin z,z)$, $r>0$, a jelek egyszerre választandók. Mindkét rész homeomorf a nyílt félsíkkal, ezért összefüggő. A folytonos $F=x\cos z+y\sin z$ függvény az egyik részen pozitív, a másikon negatív, és a felületen csak a kivett tengelyen lehetne nulla. A két rész tehát pontosan a két összefüggőségi komponens.

## 2.9. A fedőleképezés tulajdonsága

Válasszunk a $P=p(r_0,\vartheta_0)$ pont körül egy nyílt gyűrűcikket, a $r_0-\varepsilon<r<r_0+\varepsilon$, $\vartheta_0-\delta<\vartheta<\vartheta_0+\delta$ feltételekkel, ahol $0<\varepsilon<r_0$ és $0<\delta<\pi$. A teljes őskép diszjunkt nyílt téglalapok uniója, a szögintervallumokat $2k\pi$-vel eltolva, $k\in\mathbb Z$. Mindegyik téglalapról $p$ bijektív és sima inverzű, hiszen $\det Dp=r>0$ és a lokális szögág létezik.

Ez az egyenletesen fedett környezet: az alaptérben választunk egy környezetet, amelynek *teljes* ősképe homeomorf példányokra esik. Szigorúan erősebb a szürjektív lokális homeomorfizmusnál: $(0,4\pi)\to S^1$, $t\mapsto e^{it}$ szürjektív lokális diffeomorfizmus, de az $1$ pontnak egy, a többinek két ősképe van, így nem fedőleképezés.

## 2.10. Tetszőleges középpont és mozgó pont

A $T_P(x)=x-P$ eltolásból $T_P^*\omega_{0,\vartheta}=\omega_{P,\vartheta}$, ezért $W(\gamma,P)=W(T_P\circ\gamma,0)$. Minden origóra igazolt állítás átvihető.

Érdekesebb a rögzített zárt görbe mellett a $P\mapsto W(\gamma,P)$ függvény vizsgálata: folytonos (lokálisan a nevező egyenletesen távol van a nullától) és egész értékű, ezért lokálisan konstans a görbe komplementerében. A nem korlátos komponensen nulla: nagy távolságban az integrál abszolút értéke legfeljebb az út hossza osztva a pont és a görbe távolságával, és így nullához tart. Ha egy görbét elkerülő út összeköti $P$-t és $Q$-t, forgásszámuk azonos; ez adta az 1.20. feladat topológiai bizonyítását. Az összefüggőségi komponensek és a lokálisan konstans függvények ismét előkerülnek.
