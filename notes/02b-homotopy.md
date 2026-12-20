# 2.16–2.19. Homotópia és zárt 1-formák

2026. december 20. – a beszélgetés szerkesztett jegyzete.

## Homotópia

$H:[a,b]\times[0,1]\to U$, $\gamma_s(t)=H(t,s)$; $\gamma_0=\gamma$, $\gamma_1=\delta$. Rögzített végpontok esetén $H(a,s)=P$, $H(b,s)=Q$. Nem követelünk injektivitást, regularitást vagy hosszmegőrzést; az utaknak mindvégig $U$-ban kell maradniuk. Sima homotópiánál $H$ a paramétertéglalap környezetére simán kiterjeszthető.

Három szint: bármely 1-forma integrálja invariáns az átparaméterezésre; zárt 1-formáé a rögzített végpontú homotópiára; egzakt 1-formáé minden azonos végpontú út választására.

## 2.16. Analitikus bizonyítás

Legyen $R=[a,b]\times[0,1]$, $\omega=p\,dx+q\,dy$, $H(t,s)=(x(t,s),y(t,s))$.

$$
H^*\omega=A\,dt+B\,ds,\qquad A=px_t+qy_t,\quad B=px_s+qy_s,
$$

ahol $p,q$-t $H(t,s)$-ben értékeljük. A láncszabály után a vegyes második deriváltak és a szimmetrikus tagok kiesnek:

$$
B_t-A_s=(q_x-p_y)(x_ty_s-x_sy_t).
$$

Ez a $d(H^*\omega)=H^*(d\omega)$ általános azonosság konkrét esete. Zárt forma visszahúzása zárt; egzakté egzakt, mert $H^*(df)=d(f\circ H)$.

Green tétele a paramétertéglalapon adja

$$
0=\oint_{\partial R}H^*\omega
=\int_\gamma\omega+0-\int_\delta\omega-0.
$$

A felső él pozitív határirányítás mellett a $\delta$ fordítottja. Nem kell feltételezni, hogy $H$ injektív, vagy hogy a képe szabályos síkbeli tartomány: a téglalapon dolgozunk, így az orientáció és a többszörös lefedések automatikusan érvényesülnek.

### Zártság nélküli változat és közvetlen deriválás

Általános 1-formára, rögzített végpontok mellett,

$$
\int_\gamma\omega-\int_\delta\omega=\iint_R H^*(d\omega).
$$

A jobb oldal a deformáció által végigsöpört orientált cirkulációs sűrűség integrálja. Másképpen, $I(s)=\int_a^b A(t,s)\,dt$ esetén

$$
I'(s)=B(b,s)-B(a,s)-\int_a^b(q_x-p_y)(H)\det DH\,dt.
$$

Zártság és rögzített végpontok mellett mindkét hozzájárulás nulla, tehát $I$ konstans. Ez a Green-féle bizonyítás infinitézimális változata, a Cartan-féle Lie-derivált formula előképe.

Ellenpélda a zártság elhagyására: $\omega=x\,dy$ a síkon. Az origóból $(1,1)$-be jobbra majd fel haladva az integrál 1, fel majd jobbra haladva 0. Az utak a 2.13. lapos átparaméterezésével simíthatók, és lineárisan homotópok a konvex síkban. Megfordítva, ha minden rögzített végpontú sima homotópia megőrzi az integrált, akkor kis köröket a saját bázispontjukba kontrahálva és a 2.15. kritériumot alkalmazva kapjuk $d\omega=0$-t.

## 2.16. Topológiai bizonyítás

A Poincaré-lemma szerint a zárt forma lokálisan egzakt. A potenciáltartományok $U_i$ ősképei nyílt lefedést adnak a kompakt $R$-en. A Lebesgue-szám lemma alapján válasszunk olyan finom rácsozást, hogy minden $R_{ij}$ cella képe teljesen egy lokális potenciáltartományba essen.

$$
\oint_{H\circ\partial R_{ij}}\omega
=\oint_{H\circ\partial R_{ij}}df_{ij}=0.
$$

Összegezve a cellák határain: minden belső él kétszer, ellentétes irányítással szerepel. Csak a külső határ marad, tehát $\int_\gamma\omega-\int_\delta\omega=0$.

Ez a határképzés additivitásának konkrét esete. Már nem kell deriválni a homotópiát: ha az integrált az 1.16. szerinti lokális potenciálkülönbségek összegeként értelmezzük, a bizonyítás pusztán folytonos utakra és homotópiákra is működik. Egy cella határán a négy potenciálkülönbség teleszkopikusan kioltja egymást. A módszer a későbbi láncok, szimplexek és homológia alapötlete.

## 2.17. Szabad homotópia

Zárt utaknál a bázispontot engedhetjük mozogni: $H(a,s)=H(b,s)=\tau(s)$. Ekkor a két függőleges él nem feltétlenül konstans, de ugyanaz az út ellentétes irányításban, ezért

$$
0=\int_\gamma\omega+\int_\tau\omega-\int_\delta\omega-\int_\tau\omega.
$$

A periódus tehát változatlan. A rögzített bázispontú homotópia a fundamentális csoporthoz, a szabad homotópia azon belül a megfelelő konjugációs osztályokhoz vezet. A valós additív periódushomomorfizmus érzéketlen a konjugálásra.

## 2.18. A forgásszám invarianciája

Mivel $\omega_{P,\vartheta}$ zárt $\mathbb R^2\setminus\{P\}$-n, a fenti tétel szerint $W(\gamma,P)=W(\delta,P)$, ha a zárt utak homotópok ebben a tartományban. Az origó (vagy $P$) érintése nem megengedett.

Alternatív bizonyítás sima homotópiára: $s\mapsto W(\gamma_s,P)$ folytonos az integrálképlet alapján; a kompakt homotópiakép pozitív távolságra van $P$-től. A 2.4. szerint a függvény egész értékű, ezért konstans. Ez a diszkrét értékű folytonos invariáns általános elve. A 2.16–2.17. viszont szélesebb körű: bármely zárt 1-formára igaz, nemcsak egész periódusúra.

## 2.19. Ekvivalenciareláció

Reflexivitás: $H(t,s)=\gamma(t)$. Szimmetria: $H(t,1-s)$.

Tranzitivitásnál két homotópia naiv összefűzése folytonos, de nem szükségképpen sima. A 2.13. végtelenül lapos $\varphi:[0,1]\to[0,1]$ átparaméterezését alkalmazzuk:

$$
H(t,s)=
\begin{cases}
H_1(t,\varphi(2s)),&0\le s\le 1/2,\\
H_2(t,\varphi(2s-1)),&1/2\le s\le1.
\end{cases}
$$

Az illesztésnél minden pozitív $s$-rendet tartalmazó (vegyes) derivált nulla, a tisztán $t$-szerinti deriváltak megegyeznek. Fulton környezetre kiterjeszthető simasági konvencióját is teljesíthetjük: a közös közbülső út egy sima kiterjesztését választjuk, a két homotópia kiterjesztését a megfelelő végél mentén ennek megfelelően korrigáljuk, majd az $s$ szerinti lapos ragasztást alkalmazzuk. Ezzel a homotópia ekvivalenciareláció a rögzített végpontú és szabad változatban egyaránt.

## Előretekintés

Egy lyuknál a forgásszám teljes invariáns: azonos bázispontú és forgásszámú hurkok emelése azonos végpontú a konvex polárkoordináta-fedőtérben; lineáris homotópia visszavetítésével kapjuk az ekvivalenciát.

Több lyuknál ez nem elég: két külön lyukat körbejáró $a,b$ hurkok kommutátora $aba^{-1}b^{-1}$ minden lyuk körül nulla forgásszámú, mégsem kontrahálható a kétszeresen kilyukasztott síkban. Ez későbbi eredmény (a fundamentális csoport szabad csoport), és a nemkommutatív fundamentális csoport, valamint az abeli homológia/kohomológia közti különbséget mutatja.

A vektormezőkről és folyadékáramlásról szóló 2c részt egyelőre átugorjuk, a 3. fejezettel folytatjuk.
