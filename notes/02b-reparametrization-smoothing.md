# 2b – Átparaméterezés, sarkok simítása és lokális integrálkritérium (2.11–2.15)

2026. december 19. – szerkesztett jegyzet.

## 2.11–2.12. Átparaméterezés és fordított út

Legyen $\gamma:[a,b]\to U$ sima, $\omega$ egy 1-forma és $\varphi:[a',b']\to[a,b]$ sima, $\varphi(a')=a,\ \varphi(b')=b$.

Koordinátamentes rövid bizonyítás: jelöljük $h(t)=\omega_{\gamma(t)}(\gamma'(t))$-vel az integrandust és válasszunk $H'=h$ primitívet az intervallumon. A láncszabály és Newton–Leibniz szerint

$$
\int_{\gamma\circ\varphi}\omega
=\int_{a'}^{b'}h(\varphi(s))\varphi'(s)\,ds
=[H(\varphi(s))]_{a'}^{b'}
=H(b)-H(a)
=\int_\gamma\omega.
$$

Fulton feltételei nem írnak elő monotonitást vagy injektivitást: megállás, visszafordulás, oda-vissza bejárás megengedett. A hozzájárulások előjelesen kioltják egymást, ellentétben az ívhosszal. A forma zártsága sem szükséges. A primitív az intervallumon létezik, nem feltétlenül a teljes $U$ halmazon.

Ha a végpontokat felcseréljük, ugyanebből $H(a)-H(b)$ adódik; különösen $\gamma^{-1}(t)=\gamma(a+b-t)$ esetén $\int_{\gamma^{-1}}\omega=-\int_\gamma\omega$.

## 2.13. Sarkok simítása a geometriai kép megváltoztatása nélkül

### (a) Végtelenül lapos átparaméterezés

Legyen $g(t)=e^{-1/t}$ ha $t>0$, és $g(t)=0$ különben. Ez $C^\infty$, mert minden jobb oldali derivált $P_n(1/t)e^{-1/t}$ alakú, amely nullához tart $t\to0^+$ esetén; így minden derivált eltűnik a nullában. $\rho(t)=g(t)g(1-t)$ pozitív $(0,1)$-en, és minden deriváltja eltűnik a végpontokban.

$$
\varphi(t)=a+(b-a)\frac{\int_0^t\rho(s)\,ds}{\int_0^1\rho(s)\,ds}
$$

sima, $[0,1]$-et $[a,b]$-re képezi, és minden pozitív rendű deriváltja nulla $0$-ban és $1$-ben. Ha $a<b$, belül szigorúan monoton.

Alternatíva integrálás nélkül:

$$
\varphi(t)=a+(b-a)\frac{g(t)}{g(t)+g(1-t)}.
$$

A nevező minden valós $t$-re pozitív. Mindkét konstrukció természetesen konstansként folytatható az intervallum két oldalára.

### (b) Az út végpontjainak lelapítása

$\widetilde\gamma=\gamma\circ\varphi$ sima; minden pozitív rendű deriváltjának minden tagja tartalmaz $\varphi$ valamely pozitív rendű deriváltját (láncszabály, iterált láncszabály). Ezért mindkét végpontban minden ilyen derivált eltűnik.

### (c) Összeragasztás

Ha két sima út találkozási pontja azonos, és minden pozitív rendű egyoldali derivált nulla a csatlakozásnál, a két oldal minden deriváltja megegyezik. Rend szerinti indukcióval a darabonként definiált út $C^\infty$.

### (d) Szakaszonként sima út

Minden $\gamma_k$ darabot átparaméterezünk $[k-1,k]$-re a fenti módszerrel, majd összeragasztjuk. Az eredmény $\gamma^*:[0,n]\to U$ sima, azonos képpel és bejárási sorrenddel. A 2.11. és az additivitás miatt $\int_{\gamma^*}\omega=\sum_k\int_{\gamma_k}\omega$.

**Fontos:** a sarok nem tűnik el geometriailag. A mozgás megáll a sarokban, így az út mint leképezés sima, de ott nem reguláris (sebességvektora nulla). Nemnulla deriválttal valódi sarok nem simítható puszta átparaméterezéssel. A végtelen laposság analitikus nemkonstans függvényre lehetetlen: a Taylor-sor akkor konstans lenne. A konstrukció a bump-függvények és egységfelbontások előképe.

## 2.14. Elég a sima utakra ellenőrizni az egzaktságot

(i) $\omega=df$; (ii) azonos végpontú sima utak integrálja azonos; (iii) minden sima zárt út integrálja nulla.

(i) ⇒ (ii) Newton–Leibniz. (ii) ⇒ (iii) hasonlítsuk össze a zárt utat a konstans úttal. (iii) ⇒ (i): a 2.13. minden szakaszonként sima zárt út integrálját egy sima zárt út integráljával azonosítja. Az első fejezet egzaktsági tétele alkalmazható. Ha $U$ nem összefüggő, komponensenként választunk bázispontot és potenciált. A sima zárt út parametrikus végpontjaiban nem szükséges minden deriváltnak megegyeznie; a konstrukció ezt is biztosíthatja.

## 2.15. Zártság téglalapok és körlapok segítségével

Legyen $\omega=p\,dx+q\,dy$, $p,q$ legalább $C^1$, $h=q_x-p_y$. Ekkor $d\omega=h\,dx\wedge dy$.

Pozitív irányítású, $U$-ban teljes egészében benne fekvő zárt téglalap esetén Green tétele szerint

$$
\oint_{\partial R}\omega=\iint_R h\,dx\,dy.
$$

(i) $d\omega=0$ ⇒ (ii) minden ilyen téglalap határintegrálja nulla ⇒ (iii) minden pontnak van környezete, ahol ugyanez igaz. (iii) ⇒ (i): ha $h(P)>0$ vagy $h(P)<0$, a folytonosság miatt egy kis pozitív területű téglalapon azonos szigorú előjelű, így a kettős integrál nem lehet nulla. Ellentmondás.

A körlapokra ugyanígy igaz, de nem pusztán a téglalap és körlap homeomorfiája miatt: az 1-formák visszahúzásához differenciálhatóság szükséges, és a határok sarkai sem azonos simaságúak. A körlapra Green tétele közvetlenül belátható Fubini és Newton–Leibniz alapján. A $p\,dx$ hozzájárulás az alsó és felső félkör különbsége, így $-\iint_D p_y$; a $q\,dy$ a jobb és bal félkör különbsége, így $\iint_D q_x$. A két összegből adódik $\oint_{\partial D}\omega=\iint_D h$.

Az átlagértékes változat: minden $P\in U$ esetén

$$
h(P)=\lim_{r\to0^+}\frac1{\pi r^2}\oint_{\partial B(P,r)}\omega.
$$

Tehát $d\omega$ az infinitézimális egységnyi területre jutó cirkuláció. A zártság lokális tulajdonság, az egzaktság viszont globális; az origót elkerülő körlapok határán a szögforma integrálja nulla, egy origót körülvevő körvonalon viszont $2\pi$, mert a teljes körlap nem része a tartománynak.

A további általánosítás nem homeomorfiát, hanem megfelelő orientációjú, darabonként sima határt és Green–Stokes alkalmazhatóságát használja. Az egységnyi területre normalizált integrál bármely pozitív területű, a pontra összezsugorodó ilyen tartománycsaládra ugyanahhoz a $h(P)$ értékhez tart.
