# 1a–1b. Differenciálformák és vonalintegrálok

## 1.1. Lokálisan konstans függvények

Egy nyílt $U\subseteq\mathbb R^2$ halmazon $f$ akkor és csak akkor lokálisan konstans, ha minden összefüggő komponensén konstans.

**Bizonyítás.** Egy $C$ komponensben rögzítsük $P$-t. Az $A=\{Q\in C:f(Q)=f(P)\}$ halmaz és komplementere is relatíve nyílt a lokális konstansság miatt. Mivel $C$ összefüggő és $A$ nem üres, $A=C$. Fordítva minden pont körül van $U$-ban fekvő nyílt körlap, amely összefüggő, ezért ugyanazon komponenshez tartozik.

Az első irány tetszőleges topologikus térben igaz, a másodikhoz elegendő, hogy a komponensek nyíltak legyenek. Ellenpélda: $\mathbb Q$ szokásos topológiájában minden komponens egypontú, de az identitás nem lokálisan konstans.

## 1.2–1.3. Analitikus karakterizáció

$f$ lokálisan konstans pontosan akkor, ha $f_x=f_y=0$. Egy kis téglalapban először vízszintesen, majd függőlegesen haladva az egyváltozós középértéktétel miatt nem változik az érték. Fordítva triviális. Így nem üres $U$ akkor és csak akkor összefüggő, ha minden nulla differenciálú függvény konstans.

Előretekintés: $H^0_{\rm dR}(U)=\ker d_0$. Véges $n$ komponens esetén ez $\mathbb R^n$; végtelen komponensszámnál a komponensek szerint indexelt direkt szorzat.

## 1-formák, utak, integrálás

$\omega=p\,dx+q\,dy$ pontonként lineáris funkcionál az érintővektorokon:
$$
\omega_P(v)=p(P)v_x+q(P)v_y.
$$
Az euklideszi skalárszorzattal vektormezővel azonosítható, de maga a forma nem igényel metrikát.

$\gamma(t)=(x(t),y(t))$, $t\in[a,b]$ esetén
$$
\int_\gamma\omega=\int_a^b[p(\gamma(t))x'(t)+q(\gamma(t))y'(t)]\,dt
=\int_{[a,b]}\gamma^*\omega.
$$
Fulton a végpontokon túli sima kiterjesztést technikai egyszerűsítésként használja. A parametrizált út nem azonos a képével: egy kör kétszeri bejárása megduplázza az integrált.

Ha $\omega=df$, a láncszabály és Newton–Leibniz szerint $\int_\gamma df=f(Q)-f(P)$. Példa: $2x\,dx+2y\,dy=d(x^2+y^2)$. Ellenpélda az útfüggetlenségre: $x\,dy$ integrálja $(0,0)$-ból $(1,1)$-be átlón $1/2$, jobbra-fel $1$, fel-jobbra $0$.

## 1.6. A szögforma és a tartomány

$$
\omega_0=\frac{-y\,dx+x\,dy}{x^2+y^2}.
$$
Lokálisan $d\theta$, de a szög valós értékű folytonos ágát nem mindig lehet globálisan megválasztani.

| Tartomány | Potenciál |
|---|---|
| Felső félsík | $\pi/2-\arctan(x/y)$ |
| Felső és jobb félsík uniója | $2\arctan(y/(\sqrt{x^2+y^2}+x))$ |
| Bal félsík | $\pi+\arctan(y/x)$ |
| Alsó félsík | $-\pi/2-\arctan(x/y)$ |
| Negatív x félegyenes nélküli sík | $2\arctan(y/(\sqrt{x^2+y^2}+x))$ |
| $1<x^2+y^2<2$ körgyűrű | Nem létezik |
| Fulton spirális szalagja | Létezik, az alább definiált $t$ |

Az első öt képlet közvetlen deriválással ellenőrizhető; a fél-szög képlet a $\tan(\theta/2)=\sin\theta/(1+\cos\theta)$ azonosságból adódik. A felső és jobb félsík lokális szögágai az első negyedben megegyeznek, ezért össze is ragaszthatók.

A körgyűrűben válasszunk $1<R<\sqrt2$ sugarú kört. $\gamma(t)=(R\cos t,R\sin t)$ esetén $\gamma^*\omega_0=dt$, így $\oint_\gamma\omega_0=2\pi$. Egzakt forma zárt úton nullát adna.

### A spirális szalag (challenge)

$$
\Phi(r,t)=(re^t\cos t,re^t\sin t),\quad 1/2<r<2,\quad 0<t<4\pi.
$$
Azonos kép esetén $t_2-t_1=2k\pi$ és $r_1/r_2=e^{2k\pi}$. Az arány $1/4$ és $4$ közötti, ezért $k=0$. A Jacobi-determináns $re^{2t}>0$, tehát az injektív parametrizálás sima inverzzel rendelkezik. A $g(\Phi(r,t))=t$ függvény sima, és
$$
\Phi^*\omega_0=\frac{r^2e^{2t}\,dt}{r^2e^{2t}}=dt.
$$
A tartomány diffeomorf nyílt téglalappal. Nem a körbetekeredés, hanem a nem nulla körülfordulási számú **zárt** út a probléma.

### Végtelen spirál és a vastagság hatása

Ha csak az alsó sugárkorlátot töröljük ($0<r<2$, $0<t<4\pi$), a menetek átfednek: $(1,\pi)$ és $(e^{-2\pi},3\pi)$ ugyanazt a pontot adják. Az egységkör teljes egészében a képben van (a pozitív tengelyhez $t=2\pi$ választható); nincs potenciál.

A valódi végtelen befelé tekeredést a $t$ alsó korlátjának eltörlésével kapjuk, nem az $r$ korlátjának eltörlésével. Rögzített $1/2<r<2$ mellett $t\in\mathbb R$ mindkét irányban végtelen fordulatot enged, a korábbi injektivitási bizonyítás működik. $U\cong\mathbb R^2$, $g=t$, és az origóhoz közeledve $g\to-\infty$ (az origó nincs a tartományban).

Általánosan $a<r<b$, $t\in\mathbb R$ mellett az injektivitás feltétele $b/a\le e^{2\pi}$. Egyenlőségnél a nyílt határok nem tartoznak a szalaghoz. Szigorúan nagyobb aránynál minden sugárirányban átfednek a szomszédos intervallumok, az egész kilyukasztott sík lefedett.

A középvonal $\gamma(t)=(e^t\cos t,e^t\sin t)$ sebessége $\sqrt2e^t$. Az $(-\infty,0]$ szakasz hossza $\sqrt2$, bár végtelen sok fordulatot tesz. Az improprius szögintegrál kifelé $+\infty$, befelé $-\infty$. Ez nem Fulton kompakt paraméterintervallumú integrálja.

## 1.7. Sugárirányú forma

$$
\omega=\frac{x\,dx+y\,dy}{(x^2+y^2)^2}
=d\left(-\frac1{2(x^2+y^2)}\right).
$$
Polárkoordinátákban $\omega=d\rho/\rho^3$, míg $\omega_0$ lokálisan $d\theta$. A sugár globális, a valós szög nem. A lyuk nem minden formát tesz nem egzakttá, csak lehetővé teszi az akadályt.

## 1.8. Útfüggetlenség, zárt utak, egzaktság

Szakaszolt út: véges sok sima út egymás után; integrálja az integrálok összege. Fordított út integrálja az eredeti negatívja.

Ekvivalensek: (i) azonos végpontú utak integrálja azonos; (ii) minden zárt szakaszolt út integrálja nulla; (iii) $\omega=df$.

**Rövid bizonyítás.** (iii) ⇒ (i): Newton–Leibniz. (i) ⇒ (ii): összehasonlítás konstans úttal. (ii) ⇒ (i): $\gamma+\delta^{-1}$ zárt, integrálja a két integrál különbsége.

(i) ⇒ (iii): komponensenként válasszunk $P_0$-t, és definiáljuk $f(P)=\int_{P_0}^P\omega$. Ez jól definiált az útfüggetlenség miatt; az utak létezését 1.9 igazolja. Kis pozitív vagy negatív $h$ esetén
$$
f(x+h,y)-f(x,y)=\int_0^h p(x+t,y)\,dt.
$$
A Newton–Leibniz-tétel szerint $f_x=p$, analóg módon $f_y=q$. A két parciális sima, tehát $f$ sima. A negatív $h$ külön esete elkerülhető a $\sigma_h(t)=(x+th,y)$, $0\le t\le1$ parametrizálással.

A tétel karakterizáció, nem hatékony algoritmus. Egyetlen nem nulla zárt integrál cáfolja az egzaktságot, de az összes görbe ellenőrzése nem praktikus. Később a zártság lokális ellenőrzése és homológiai generátorokon vett integrálok oldják meg ezt.

## 1.9. Összefüggőség és utak

Nyílt síkbeli halmaz akkor és csak akkor összefüggő, ha bármely két pontja szakaszolt úttal összeköthető. Az útösszefüggőség implikálja az összefüggőséget, mert az intervallum folytonos képe összefüggő.

Fordítva legyen $A$ a rögzített $P_0$-ból töröttvonallal elérhető pontok halmaza. Minden pont körüli kis, $U$-ban fekvő körlap vagy teljesen $A$-ban van, vagy teljesen kívül: a körlap pontjai egyenessel összeköthetők. Így $A$ és komplementere nyílt, tehát $A=U$.

Általános terekben a fordított implikáció hamis: a topológus szinuszgörbéje $\{(x,\sin(1/x)):0<x\le1\}\cup(\{0\}\times[-1,1])$ összefüggő, de nem útösszefüggő.

### Challenge: sima, injektív, reguláris ív

Különböző végpontok esetén válasszunk töröttvonalat. A metszéspontokban felosztva véges gráfot kapunk; átfedő éleket is bontsuk fel. Egy egyszerű gráfút eltávolítja a hurkokat. Az egyszerű töröttvonal csúcsai körül válasszunk egymástól és a nem szomszédos élektől elválasztott kis körlapokat $U$-ban.

Paraméterezzük ívhosszal az $\alpha$ töröttvonalat, és a végpontokon túl egyenesen folytassuk. Páros, nemnegatív, egységintegrálú, $(-\varepsilon,\varepsilon)$ tartójú simítófüggvénnyel:
$$
\gamma_\varepsilon(t)=\int_{\mathbb R}\varphi_\varepsilon(s)\alpha(t-s)\,ds.
$$
A konvolúció sima; a párosság miatt az egyenes részek és a végpontok változatlanok. Elég kis $\varepsilon$ mellett a módosítások csak az elkülönített sarokkörnyezetekben történnek. Ott a derivált a két szomszédos egységirány $v_1,v_2$ konvex kombinációja; ezek nem ellentétesek, ezért a derivált nem nulla, és a $v_1+v_2$ irányú vetület szigorúan monoton. Ez helyi injektivitást ad. A sarokkörnyezetek elszigeteltsége és a változatlan egyenes részek biztosítják a globális injektivitást is. A görbe $U$-ban marad. Egyszerű köríves lekerekítés önmagában csak $C^1$ lenne.

## Kapcsolat a következő résszel

Az 1.1 a potenciál egyértelműségét biztosítja komponensenként konstans erejéig; az 1.9 az utak létezését; az 1.8 az egzaktság és útfüggetlenség kapcsolatát. Következő lépés: mikor elegendő a lokális deriválási feltétel?
