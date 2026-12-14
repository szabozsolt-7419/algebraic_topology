# 1c. Az egzaktság kritériuma

## 1.10. Zárt és egzakt formák

Ha $\omega=p\,dx+q\,dy=df$, akkor $p_y=q_x$ a vegyes deriváltak felcserélhetősége miatt. Fulton 2-formája $h\,dx\,dy$ a modern jelölésben $h\,dx\wedge dy$.

$$
d\omega=(q_x-p_y)\,dx\wedge dy,\qquad d(df)=0.
$$

A szükséges feltétel általában nem elégséges: a szögforma az origó nélküli síkon zárt, de nem egzakt. Az egzaktság lokális és globális akadályait el kell különíteni. Például $x\,dy$ még lokálisan sem egzakt, a szögforma minden kis környezetben az.

A de Rham-komplexus:
$$
\Omega^0(U)\xrightarrow{d_0}\Omega^1(U)\xrightarrow{d_1}\Omega^2(U),\quad d_1d_0=0.
$$
Ezért $\operatorname{im}d_0\subseteq\ker d_1$, és a különbséget a $H^1_{\rm dR}(U)=\ker d_1/\operatorname{im}d_0$ faktorvektortér méri.

## Green tétele téglalapra

Legyen $R=[a,b]\times[c,d]\subset U$, és a határ irányítása pozitív (óramutató járásával ellentétes). Fulton négy szakasza: $\gamma_1(t)=(t,c)$, $\gamma_2(t)=(b,t)$, $\gamma_3(t)=(t,d)$, $\gamma_4(t)=(a,t)$. Az első és harmadik növekvő $x$, a második és negyedik növekvő $y$ szerint parametrizált.

$$
\int_{\partial R}\omega=\int_{\gamma_1}\omega+\int_{\gamma_2}\omega-\int_{\gamma_3}\omega-\int_{\gamma_4}\omega.
$$

**Bizonyítás.** A vízszintes oldalak hozzájárulása
$$
I_x=\int_a^b[p(x,c)-p(x,d)]\,dx
=-\int_a^b\int_c^d p_y(x,y)\,dy\,dx.
$$
A függőleges oldalak hozzájárulása
$$
I_y=\int_c^d[q(b,y)-q(a,y)]\,dy
=\int_c^d\int_a^b q_x(x,y)\,dx\,dy.
$$
Newton–Leibniz és Fubini tehát:
$$
\boxed{\int_{\partial R}\omega=\iint_R(q_x-p_y)\,dx\,dy=\int_Rd\omega.}
$$
Ehhez $C^1$ együtthatók is elegendők.

### Geometriai értelmezés

A külső derivált a lokális cirkuláció sűrűsége. Egy $P$-re zsugorodó téglalap esetén
$$
(q_x-p_y)(P)=\lim_{R\to P}\frac{\oint_{\partial R}\omega}{\operatorname{Area}(R)}.
$$
Példa: $\omega=-y\,dx+x\,dy$ esetén $d\omega=2\,dx\wedge dy$, ezért a határintegrál a terület kétszerese. Innen a területképlet:
$$
A=\tfrac12\oint_{\partial R}(x\,dy-y\,dx).
$$
Sokszög esetén ebből származik a cipőfűzőképlet: $A=\frac12|\sum_i(x_i y_{i+1}-x_{i+1}y_i)|$, ciklikus indexeléssel.

### Belső határok kiejtése

Egymás mellé helyezett téglalapok közös élei ellentétes irányításúak, így az integráljaik kiesnek. A belső tartomány integráljai összeadódnak. Ez a Stokes-tétel lokális-globális bizonyításának egyik alapelve.

Lyukas tartományban a belső határ nem tűnik el. Körgyűrűn a szögformára a külső és belső határ integrálja $2\pi$ és $-2\pi$, így a teljes határintegrál nulla, összhangban $d\omega_0=0$-val. Az egyetlen külső kör integráljára nem alkalmazható a kitöltött körlap Green-tétele, mert az origóban a forma nem értelmezett.

## 1.11. lemma

Ha $d\omega=0$, a téglalap határintegrálja nulla:
$$
\int_{\gamma_1}\omega+\int_{\gamma_2}\omega=\int_{\gamma_3}\omega+\int_{\gamma_4}\omega.
$$
Két tengelypárhuzamos út között eltolhatjuk a sarkot, amíg az általuk közrezárt téglalap a tartományban marad.

## 1.12. tétel: nyílt intervallumok szorzata

Legyen $U=(a,b)\times(c,d)$, akár végtelen végpontokkal. Minden zárt 1-forma egzakt.

### Fulton két potenciáljelöltje

Rögzítsük $(x_0,y_0)$-t, és definiáljuk a fel-jobbra és jobbra-fel út integráljait:
$$
f(x,y)=\int_{y_0}^y q(x_0,t)\,dt+\int_{x_0}^x p(s,y)\,ds,
$$
$$
g(x,y)=\int_{x_0}^x p(s,y_0)\,ds+\int_{y_0}^y q(x,t)\,dt.
$$

Miért kell két függvény? Nem szükségszerű: a bizonyítási trükk az integráljel alatti deriválás elkerülése. $f_x=p$ közvetlenül Newton–Leibnizből, mert az első tag független $x$-től, a másodikban $x$ csak felső határ. $g_y=q$ ugyanígy. A másik derivált esetén a teljes utolsó szakasz elmozdul, ezért az integrandus is változik.

Az 1.11. lemma szerint $g-f=0$ (a téglalap körüli integrál, megfelelő előjellel). Így $f_y=g_y=q$, tehát $df=\omega$.

### Rövidebb analitikus változat

Elég az első függvény:
$$
f_y=q(x_0,y)+\int_{x_0}^x p_y(s,y)\,ds
=q(x_0,y)+\int_{x_0}^x q_x(s,y)\,ds=q(x,y).
$$
Mivel $f_x=p$, kész. A simaság biztosítja az integráljel alatti deriválást.

Fulton geometriai megközelítése előkészíti az utak deformációját. A teljes útfüggetlenséget nem kell minden útra külön ellenőrizni: a potenciál konstrukciója után 1.8 adja.

## 1.13. gyakorlat: körlap, konvex és csillagszerű tartomány

Körlap esetén válasszuk a középpontot $(a,b)$-nek. A középpont és $(x,y)$ által meghatározott tengelypárhuzamos téglalap a körlapban marad, mivel minden pontjára
$$
(u-a)^2+(v-b)^2\le(x-a)^2+(y-b)^2<r^2.
$$
Az 1.12 bizonyítása változatlanul alkalmazható. Általános konvex tartományban a téglalap kilóghat (például ferde keskeny sáv), de a két pont közötti egyenes szakasz benne marad.

A körlap konvex, a konvex tartomány csillagszerű. Elég tehát a legerősebb állítást, a csillagszerű esetre vonatkozót bizonyítani.

### Analitikus bizonyítás csillagszerű tartományra

Tegyük fel koordinátaeltolás után, hogy a csillagközéppont az origó. A sugárirányú szakasz integráljával definiáljuk:
$$
f(x,y)=\int_0^1[xp(tx,ty)+yq(tx,ty)]\,dt.
$$
A csillagszerűség biztosítja, hogy az integrandus végig értelmezett. A láncszabály és $q_x=p_y$ miatt (minden együttható a $(tx,ty)$ pontban értendő):
$$
f_x=\int_0^1(p+txp_x+tyq_x)\,dt
=\int_0^1(p+txp_x+typ_y)\,dt
=\int_0^1\frac d{dt}[tp(tx,ty)]\,dt=p(x,y).
$$
Hasonlóan:
$$
f_y=\int_0^1(q+txp_y+tyq_y)\,dt
=\int_0^1\frac d{dt}[tq(tx,ty)]\,dt=q(x,y).
$$
Így $df=\omega$.

### Geometriai bizonyítás Green tételével

Definiáljuk $f(P)=\int_{[P_0,P]}\omega$. Válasszunk $Q$-t $P$ kellően kis körlapjában, amely teljesen $U$-ban van. A $PQ$ szakasz a körlapban van, és a csillagszerűség miatt minden rajta lévő pont összeköthető $P_0$-lal. A teljes $P_0PQ$ háromszög tehát $U$-ban található.

Green tétele háromszögre:
$$
0=\int_{P_0P}\omega+\int_{PQ}\omega-\int_{P_0Q}\omega.
$$
Ezért $f(Q)-f(P)=\int_{PQ}\omega$. A vízszintes és függőleges kis elmozdulásokra Newton–Leibniz adja $f_x=p$ és $f_y=q$. Elfajuló háromszög esetén az állítás a szakaszintegrál additivitásából következik.

Itt háromszögre is szükség van Green tételére: ez külön levezethető Newton–Leibniz és Fubini alapján, vagy megfelelő parametrizálással. A téglalapra szóló tétel önmagában nem azonos a háromszögre szólóval.

## Előretekintés: Poincaré-lemma és topológia

A csillagszerűség a $H(P,t)=P_0+t(P-P_0)$ összehúzást teszi lehetővé. Általános sokaságokon:
$$
\text{konvex}\Rightarrow\text{csillagszerű}\Rightarrow\text{kontraktibilis}\Rightarrow\text{egyszeresen összefüggő}
$$
(az első két fogalom az euklideszi tartományokra vonatkozik).

Egyszeresen összefüggő sima sokaságon minden zárt 1-forma egzakt. Zárt formák integrálja homotópiainvariáns zárt utakra, ezért a konstans úttá húzható görbék integrálja nulla. Általánosan a pontos feltétel $H^1_{\rm dR}(U)=0$; nem minden sokaságon szükséges az egyszeres összefüggőség.

Praktikus ellenőrzés: előbb $p_y=q_x$, majd ha szükséges, az első homológia generátorain vett integrálok. A kilyukasztott síkon egyetlen kör elég; két külön lyukat tartalmazó egyszerű síkbeli tartományon két független kör.

A Poincaré-lemma pozitív fokszámú formákra csillagszerű tartományon is igaz. A radiális homotópiaoperátor $K$ kielégíti $dK+Kd=\mathrm{id}$-t pozitív fokban; zárt $\omega$ esetén $\omega=dK\omega$. A fenti sugárirányú integrál éppen a $K$ operátor 1-formákra vonatkozó változata.
