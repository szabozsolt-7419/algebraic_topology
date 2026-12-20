# 3a – A forgásszám folytonos utakra (3.1–3.3)

2026. december 20. – a beszélgetés szerkesztett jegyzete. A 2c szakaszt átmenetileg kihagytuk.

## Motiváció: miért kell újra definiálni?

A 2. fejezet $W(\gamma,P)=(2\pi)^{-1}\int_\gamma\omega_{P,\vartheta}$ képlete klasszikus vonalintegrált használt, amely sima vagy szakaszonként sima utat igényel. A forgásszám ezzel szemben tisztán topológiai információ: csak a nettó szögváltozást méri, nem az ívhosszt vagy a regularitást. Már az 1.16. lokális potenciálkülönbségekkel definiált integráljában láttuk a megfelelő technika alapját.

## Körcikkek és lokális szögágak

$p_P(r,\vartheta)=P+(r\cos\vartheta,r\sin\vartheta)$. Ha $r>0$ és $\vartheta_1<\vartheta<\vartheta_2$ egy nyílt, legfeljebb $2\pi$ hosszúságú szögintervallum, akkor $p_P$ leszűkítése bijektív és folytonos. Nyílt is, mert a tartomány bázisát alkotó nyílt téglalapokat nyílt gyűrűcikkekbe képezi. Így homeomorfizmus; az inverz szögkoordinátája folytonos. Sima inverz is létezik, de erre itt nincs szükség. Két, ellentétes irányú félegyenes mentén felvágott sík is elegendő lefedés lenne.

Két folytonos szögág különbsége $2\pi\mathbb Z$-értékű folytonos függvény. Ezért összefüggő halmazon konstans, de egy nem összefüggő metszet különböző komponensein eltérhet.

## Az új definíció

$\gamma:[a,b]\to\mathbb R^2\setminus\{P\}$ legyen tetszőleges folytonos út. A körcikkek visszahúzott nyílt lefedésére a kompakt intervallumon alkalmazzuk a Lebesgue-szám lemmát. Válasszunk felosztást $a=t_0<\cdots<t_n=b$, hogy $\gamma([t_{i-1},t_i])\subset U_i$ egy körcikkben legyen, és jelölje $\vartheta_i$ annak lokális szögágát, $P_i=\gamma(t_i)$.

$$
W(\gamma,P)=\frac1{2\pi}\sum_{i=1}^n[\vartheta_i(P_i)-\vartheta_i(P_{i-1})].
$$

Nincs deriválás, klasszikus integrálás vagy végességfeltétel az ívhosszra. A kompaktság és folytonosság biztosítja a véges felosztás létezését.

## 3.1(a). Jól definiáltság

1. Másik ág ugyanazon a körcikken $2k\pi$ konstanssal tér el, amely a különbségben kiesik.
2. Másik körcikk választásakor a két ág különbsége a metszet azon összefüggő komponensén konstans, amely a teljes útszakasz képét tartalmazza (az intervallum folytonos képe összefüggő). Így az útszakasz végpontjai közti szögkülönbség ugyanaz. Nem kell a két körcikk teljes metszetének összefüggőnek lennie.
3. Új osztópont beiktatásakor ugyanazt az ágat használva a közbülső érték kiesik. Tetszőleges két felosztás összehasonlítható a közös finomításukkal, így ugyanaz az eredmény.

Ez a közös finomítás módszere, ugyanaz a jól definiáltsági technika, mint az 1.16. integráljánál.

## 3.1(b). Egészértékűség és az útemelés

Zárt útnál $P_n=P_0$; a ciklikusan átrendezett összeg

$$
2\pi W=\sum_{i=1}^n[\vartheta_i(P_i)-\vartheta_{i+1}(P_i)],
\qquad \vartheta_{n+1}=\vartheta_1
$$

minden tagja $2\pi$ egész többszöröse. Így $W\in\mathbb Z$ (a 2.5. bizonyítása deriválás nélkül).

Általános, nyitott útnál válasszuk a kezdőpont $\vartheta_a$ szögét. Az első lokális ágat toljuk el a megfelelő $2\pi$ egész többszörösével, majd minden további ágat úgy, hogy az előző szakasz végén ugyanazt a szöget adja. Az összeragasztott $\Theta:[a,b]\to\mathbb R$ folytonos és

$$
\gamma(t)=P+r(t)(\cos\Theta(t),\sin\Theta(t)),\qquad
\Theta(b)-\Theta(a)=2\pi W(\gamma,P).
$$

A kezdőérték megadásával egyértelmű: két emelés különbsége folytonos, $2\pi\mathbb Z$-értékű, ezért konstans. Ez a folytonos útemelési tétel konkrét esete. A polárkoordináta-fedőtérben a teljes út globális szögkoordinátát kap, miközben az alaptérben nem létezik globális valós szögfüggvény.

## 3.2. Egyezés a régi definícióval

A körcikken a valódi lokális szögág sima, és $d\vartheta_i=\omega_{P,\vartheta}$. Sima (vagy szakaszonként sima) út esetében az egzakt forma alapképlete alapján

$$
\int_{\gamma|_{[t_{i-1},t_i]}}\omega_{P,\vartheta}
=\vartheta_i(P_i)-\vartheta_i(P_{i-1}).
$$

Összegezve és $2\pi$-vel osztva megkapjuk a régi integráldefiníciót. A folytonos definíció tehát valódi kiterjesztés.

## 3.3. Globális szögág esetén nulla a periódus

Ha létezik $\vartheta:U\to\mathbb R$ folytonos szögfüggvény, akkor ezt használhatjuk minden útszakaszon (a lokális szögágakkal való egyezés a különbség konstansságából adódik). Így a teljes összeg teleszkopikus:

$$
2\pi W(\gamma,P)=\vartheta(\gamma(b))-\vartheta(\gamma(a)).
$$

Zárt útra ez nulla. Megfordítva, ha minden zárt folytonos út forgásszáma nulla, akkor komponensenként egy $Q$ kezdőpont és $\vartheta_Q$ kezdőszög választásával $\vartheta(x)=\vartheta_Q+2\pi W(\gamma_{Q,x},P)$ útfüggetlen globális szögágat ad. Az útfüggetlenség az összefűzés additivitásából és a megfordítás előjelváltásából, a folytonosság a lokális szögágakkal való konstans eltérésből következik. A nyílt síkbeli tartomány összefüggő komponensei útösszefüggők. Ez analízis nélkül megismétli az első fejezet egzaktsági gondolatát.

## Kitekintések

A $u(t)=e^{i\alpha(t)}$, $\alpha(t)=t\sin(1/t^2)$ ($t>0$), $\alpha(0)=0$ példa folytonos, az egységkörön végtelen ívhosszú (a váltakozó kitérések nagyságai nagyságrendileg $1/\sqrt n$, összegük divergens). A folytonos forgásszám mégis értelmes, mert a nettó szögváltozás véges. A kompakt intervallumon definiált, pontot elkerülő út szögemelése folytonos, ezért korlátos; végtelen egyirányú teljes fordulat nem lehetséges ebben a keretben. A korábbi origóhoz tartó végtelen spirál nem ilyen út a zárt paraméterintervallumon, hiszen határpontja a kivett origó.

A következő általánosítás a fokszám: $f:S^1\to S^1$ folytonos leképezéshez a $t\mapsto f(e^{it})$ zárt út forgásszámát rendeljük. A lokális fokszámot izolált őskép körüli kis kör képének forgásszáma adja. Ezek előretekintések; a homotópiainvarianciát és az alkalmazásokat a következő szakaszok tárgyalják.
