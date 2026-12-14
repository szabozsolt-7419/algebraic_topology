# 1.15–1.16. Lokális potenciálok és folytonos utak

## 1.15. Induktív összeragasztás

Legyen $U=\bigcup_{i=1}^nU_i$, $\omega|_{U_i}$ egzakt, és $(U_1\cup\cdots\cup U_i)\cap U_{i+1}$ összefüggő minden $i<n$ esetén. Jelöljük $V_i=\bigcup_{j=1}^i U_j$-vel. Az egzaktság $V_1$-en adott. Ha $V_i$-n igaz, az 1.14. lemma $V_i$ és $U_{i+1}$ halmazokra alkalmazva igazolja $V_{i+1}$-en is. Indukcióval kész.

Nem elegendő a szomszédos tagok metszetének összefüggősége: egy gyűrűs lefedés utolsó tagja két külön komponensben találkozhat az addigi unióval, és a két illesztési konstans eltérhet. A feltétel elegendő, nem szükséges.

## 1.16. Integrálás lokális potenciálokkal

Legyen $\omega$ zárt 1-forma a nyílt $U$ halmazon és $\gamma:[a,b]\to U$ sima út. Az 1.12. szerint minden pontnak van téglalap alakú környezete, ahol $\omega=df_i$. Létezik olyan véges felosztás $a=t_0<\cdots<t_n=b$, hogy $\gamma([t_{i-1},t_i])\subset U_i$ és $\omega|_{U_i}=df_i$.

**Bizonyítás.** A lokális potenciált hordozó nyílt környezetek visszahúzásai $\gamma^{-1}(U_i)$ relatíve nyílt lefedést adnak a kompakt $[a,b]$ intervallumon. A Lebesgue-szám lemma alapján kellően finom felosztás minden részintervalluma egy lefedő tagban fekszik. Az integrál additivitása és az 1.4. tétel alapján, $P_i=\gamma(t_i)$ jelöléssel:
$$
\int_\gamma\omega=\sum_{i=1}^n[f_i(P_i)-f_i(P_{i-1})].
$$

Átrendezve:
$$
\int_\gamma\omega=f_n(P_n)-f_1(P_0)+\sum_{i=1}^{n-1}(f_i-f_{i+1})(P_i).
$$
Zárt út esetén $P_n=P_0$, $f_{n+1}=f_1$, így
$$
\oint_\gamma\omega=\sum_{i=1}^n(f_i-f_{i+1})(P_i).
$$
A periódust a lokális potenciálok átmeneti eltérései adják; ez a Čech-kociklus és a periódusok közötti kapcsolat konkrét megjelenése.

**Példa.** Az origó nélküli síkon a szögforma $\omega_0=(-y\,dx+x\,dy)/(x^2+y^2)$. Az egységkört négy pozitív irányú negyedkörre bontva mindegyikhez választható lokális szögág, amely a kezdőpontban 0, a végpontban $\pi/2$. Az integrál $4\pi/2=2\pi$, globális potenciál nélkül.

## Kiterjesztés folytonos utakra

A fenti összegben nem szerepel $\gamma'$; a felosztás létezéséhez is csak folytonosság és kompaktság kell. Ezért zárt 1-formát tetszőleges folytonos útra integrálhatunk ezzel a definícióval, akár végtelen hosszúságú útra is.

**Jól definiáltság.** Felosztás finomításakor a közbeiktatott végpontok hozzájárulásai kiesnek. Ha egy útdarab két potenciáltartományban van, a potenciálok különbsége lokálisan konstans; az útdarab összefüggő képe a metszet egy komponensében marad, így a két végpont közötti potenciálkülönbség ugyanaz. Két felosztás közös finomítása igazolja a választásoktól való függetlenséget.

## Homotópiainvariancia (előretekintés)

Legyen $H:[0,1]^2\to U$ folytonos, rögzített végpontú úthomotópia. A lokális potenciáltartományok visszahúzott lefedésének Lebesgue-száma alapján osszuk a négyzetet elég finom téglalaprácsra. Minden kis cella teljes képe egy potenciáltartományban van, ezért határának képe mentén az integrál nulla. Összegezve a közös élek ellenkező irányításuk miatt kiesnek. A két oldalsó konstans út integrálja nulla, ezért
$$
\int_{\gamma_0}\omega=\int_{\gamma_1}\omega.
$$
Ehhez nem szükséges a homotópia differenciálhatósága, sem Green tételének közvetlen alkalmazása.

A zárt forma periódushomomorfizmusa:
$$
I_\omega:\pi_1(U,P_0)\to(\mathbb R,+),\quad [\gamma]\mapsto\oint_\gamma\omega.
$$
Az additivitás miatt homomorfizmus; az abeli célcsoport miatt az első egész együtthatós homológián keresztül faktorizálódik. Az origó nélküli síkon $I_{\omega_0}(n)=2\pi n$. Így elegendő generátorokon ellenőrizni a periódusok eltűnését.

A lényeg: a lokális analitikus információ a potenciálokban marad, a globális műveletekhez már elég a folytonosság, a kompaktság és az algebra. Az 1.14–1.15 a globális potenciál létezését biztosító feltételeket vizsgálja; az 1.16 akkor is működik, ha a globális ragasztás lehetetlen.
