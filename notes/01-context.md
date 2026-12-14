# Kitekintések az első fejezethez

Ezek a beszélgetések során felmerült, a tankönyv aktuális szintjén túlmutató magyarázatok.

## 1. Lyukak, szingularitások és globális akadályok

Az origó eltávolítása után az $1/(x^2+y^2)$ és a $\sin(1/\sqrt{x^2+y^2})$ sima függvények, bár az origóhoz közeledve az egyik divergens, a másik egyre gyorsabban oszcillál. A folytonosság a tartomány pontjaira vonatkozik. Ez azonban önmagában nem topológiai invariáns: egy egyszerű tartomány határán is felléphet hasonló viselkedés.

A mélyebb jelenség: a szög lokálisan jól definiált, de a kilyukasztott síkon nincs globális folytonos valós értékű szögág. A $\omega_0=(-y\,dx+x\,dy)/(x^2+y^2)$ globális forma, amely lokálisan egzakt. Az egységkör integrálja $2\pi$, ezért globálisan nem egzakt. Egy további félegyenes eltávolítása megszünteti ezt az akadályt.

A nulladik de Rham-kohomológia az összefüggő komponenseket érzékeli, az első a zárt 1-formák globális egzaktsági akadályait. A geometriai, analitikus és topológiai bonyolultság nem ugyanaz (lásd a végtelen spirált).

## 2. Külső algebra és a vektoriális szorzat

A külső szorzat bilineáris és alternáló: $u\wedge u=0$, $u\wedge v=-v\wedge u$. Két vektor irányított síkelemét, nem egy merőleges vektort reprezentál. A $\Lambda^k V$ dimenziója $\binom nk$, a teljes külső algebra dimenziója $2^n$.

Három dimenzióban:
$$
u\wedge v=(u_1v_2-u_2v_1)e_1\wedge e_2+
(u_1v_3-u_3v_1)e_1\wedge e_3+
(u_2v_3-u_3v_2)e_2\wedge e_3.
$$
Ugyanezek az együtthatók jelennek meg a keresztszorzatban. Orientált euklideszi térben a pontos kapcsolat:
$$
u\times v=(\star(u^\flat\wedge v^\flat))^\sharp.
$$
A $\flat,\sharp$ a metrika által biztosított vektor–kovektor azonosítás. A Hodge-csillag $k$-formából $(n-k)$-formát képez; három dimenzióban a 2-forma duálisa 1-forma. Négy dimenzióban a 2-forma duálisa ismét 2-forma, ezért nincs ugyanez a természetes merőlegesvektor-konstrukció. Hét dimenzióban létezik más, speciális keresztszorzat, további struktúrával.

A külső szorzás az eredeti vektortérből magasabb fokú térbe vezet; innen érthető a külső elnevezés (nem állítás a szó pontos történeti eredetéről).

A differenciálformák kovektorok külső algebrájában élnek:
$$
(\alpha\wedge\beta)(u,v)=\alpha(u)\beta(v)-\alpha(v)\beta(u).
$$
Ha $\alpha=a\,dx+b\,dy$, $\beta=c\,dx+d\,dy$, akkor $\alpha\wedge\beta=(ad-bc)dx\wedge dy$. A $dx\wedge dy$ az előjeles terület koordinátaformája.

A külső deriválás:
$$
d(p\,dx+q\,dy)=dp\wedge dx+dq\wedge dy=(q_x-p_y)dx\wedge dy.
$$
Az antiszimmetria eltünteti az ismétlődő koordinátadifferenciálokat. A háromdimenziós gradiens, rotáció és divergencia megfelelő metrikus azonosítások mellett ugyanannak a $d$ operátornak a különböző fokszámú megjelenései. $\operatorname{curl}\operatorname{grad}=0$ és $\operatorname{div}\operatorname{curl}=0$ a $d^2=0$ speciális esetei.

## 3. Green tétele koordinátatranszformációval

Legyen $\Phi:R\to D$ megfelelő sima, orientációtartó parametrizálás. A visszahúzás:
$$
\Phi^*\omega=(p x_u+q y_u)\,du+(p x_v+q y_v)\,dv,
$$
ahol $p,q$ a $\Phi(u,v)$ pontban értendők.
$$
\Phi^*(dx\wedge dy)=\det(D\Phi)\,du\wedge dv.
$$
A Jacobi-determináns a külső szorzásból adódik. A döntő természetességi azonosság:
$$
d\Phi^*=\Phi^*d.
$$
Így
$$
\int_{\partial D}\omega=\int_{\partial R}\Phi^*\omega
=\int_Rd(\Phi^*\omega)=\int_R\Phi^*d\omega=\int_Dd\omega.
$$
Nem minden tartomány egyetlen téglalap diffeomorf képe; például a körgyűrű nem az. Felosztás, orientációk és a belső határok kiejtése szükséges. Általános sima sokaságon koordinátatérképek és egységfelbontás szolgálnak a lokalizációra. A sarkokat és esetleges degenerált parametrizálásokat külön gondosan kell kezelni.

## 4. Stokes-tétel és a dimenziócsökkentés

Kompakt orientált $n$-dimenziós sima sokaságon (megfelelő határregularitással), $(n-1)$-formára:
$$
\boxed{\int_Md\omega=\int_{\partial M}\omega.}
$$

Newton–Leibniz, Green, a klasszikus térbeli Stokes és a Gauss–Osztrogradszkij-tétel ennek speciális esetei. Az intervallum határa a végpontok előjeles különbsége. Metrika a formás Stokes-tételhez nem kell.

### Bizonyítás n-dimenziós téglatestre

$R=\prod_i[a_i,b_i]$ esetén írjuk
$$
\omega=\sum_{i=1}^n(-1)^{i-1}f_i\,dx_1\wedge\cdots\wedge\widehat{dx_i}\wedge\cdots\wedge dx_n.
$$
A kalap a tényező kihagyását jelenti. Külső deriválással csak az $x_i$ szerinti derivált marad:
$$
d\omega=\left(\sum_i\partial_i f_i\right)dx_1\wedge\cdots\wedge dx_n.
$$
Fubini és Newton–Leibniz:
$$
\int_{a_i}^{b_i}\partial_i f_i\,dx_i=f_i|_{b_i}-f_i|_{a_i}.
$$
A többi változó integrálása az ellenkező irányítású szemközti lapokon történik. Összegezve megkapjuk a Stokes-tételt.

A rekurzív intuíció helyes a dimenziócsökkentés értelmében, de nem szükséges indukció: minden dimenzió közvetlenül egydimenziós Newton–Leibnizre vezethető vissza.

A határképzés második alkalmazása nem újabb nemtriviális határt ad: $\partial^2=0$. Minden közös él kétszer, ellentétes előjellel szerepel. A formák oldalán $d^2=0$.

## 5. Homológia, kohomológia és diszkretizáció

A láncokon a határképzés csökkenti, a formákon a külső deriválás növeli a fokszámot:
$$
C_2\xrightarrow{\partial}C_1\xrightarrow{\partial}C_0,\qquad
\Omega^0\xrightarrow d\Omega^1\xrightarrow d\Omega^2.
$$
Stokes kapcsolja össze őket:
$$
\langle C,d\omega\rangle=\langle\partial C,\omega\rangle.
$$
A zárt formák határokon, az egzakt formák ciklusokon nulla integrált adnak. Innen motiválható $H_k=\ker\partial/\operatorname{im}\partial$ és $H^k_{\rm dR}=\ker d/\operatorname{im}d$. A pontos kapcsolatot a de Rham-tétel adja.

Diszkrét külső kalkulusban a csúcsokhoz értékeket, az élekhez vonalintegrálokat, a lapokhoz felületi integrálokat rendelünk. A diszkrét külső deriváltak incidenciamátrixokból épülnek fel, elemeik előjeles egészek, és $D_1D_0=0$ algebrailag pontos. Ez fontos a megmaradási azonosságokat tiszteletben tartó numerikus modelleknél.

## 6. Fizika

Faraday törvénye rögzített felületre:
$$
\oint_{\partial S}\mathbf E\cdot d\mathbf r
=-\frac d{dt}\int_S\mathbf B\cdot d\mathbf S.
$$
Maxwell egyenletei differenciálformás alakban, megfelelő konvenciókkal: $dF=0$, $d\star F=J$. A Hodge-csillag a téridő metrikáját használja, a külső derivált önmagában nem. A mágneses monopólus matematikai modellje globálisan nem egzakt zárt 2-formára példa.

## 7. Kozmológiai gondolatkísérletek

Négy különböző kérdés: folytonosság, topológia, metrika/görbület, illetve határ és térfogat. Az általános relativitáselmélet téridőmodellje lokálisan euklideszi topológiájú négydimenziós sokaság, de nem feltétlenül globálisan $\mathbb R^4$.

- A lapos háromtórusz $T^3=\mathbb R^3/\mathbb Z^3$ véges térfogatú, határ nélküli és nulla görbületű lehet. Az ellentétes kockalapok azonosítása nem fizikai fal. Megfelelő irányú fény körbeérhet, ha a kozmikus tágulás és a rendelkezésre álló idő megengedi. Ismétlődő galaxis- vagy háttérsugárzás-mintázatok lehetséges megfigyelési jelek.
- $\mathbb{RP}^3=S^3/(p\sim-p)$, fundamentális csoportja $\mathbb Z/2$. Egy nemtriviális hurok kétszer bejárva kontraktibilis. Zárt valós 1-formára $2\int_\gamma\omega=0$, ezért $\int_\gamma\omega=0$. Így $H^1_{\rm dR}(\mathbb{RP}^3)=0$, bár a tér nem egyszeresen összefüggő. A valós kohomológia nem érzékeli a torsiót.
- A Poincaré-körlap metrikája $ds^2=4(dx^2+dy^2)/(1-x^2-y^2)^2$. Sugárirányban $d(0,r)=\ln((1+r)/(1-r))\to\infty$ ha $r\to1^-$. A határ nem része a térnek; a hiperbolikus tér homogén, a fizika nem szükségképpen változik a koordinátahatár felé. $\mathbb H^n$ homeomorf $\mathbb R^n$-nel, bár metrikája más.
- Egy fekete lyuk eseményhorizontja nem egyszerűen eltávolított pont vagy fizikai fal. A klasszikus szingularitás geodetikus inkomplettséggel jellemezhető. A Schwarzschild-külső térbeli metszete $(2M,\infty)\times S^2$ (geometrizált egységekben), homotópiaekvivalens $S^2$-tel. $\pi_1=0$, de $H^2_{\rm dR}\cong\mathbb R$.
- A téridő fundamentális folytonossága nyitott kérdés. A kvantumgravitációs hipotézisek nem kísérletileg igazolt állítások a tér diszkrétségéről. A Planck-hossz sem bizonyított legkisebb távolság.

A lokális Einstein-egyenletek önmagukban nem rögzítik a globális topológiát. A közel nulla térbeli görbület megfigyelése sem bizonyítja az euklideszi topológiát. A kozmológiai példák itt matematikai motivációk, nem állítások arról, hogy ténylegesen ilyen univerzumban élünk.

## További olvasás

Raoul Bott és Loring W. Tu: *Differential Forms in Algebraic Topology* — a de Rham-komplexus, a Mayer–Vietoris-sorozat, a Čech–de Rham-komplexus és karakterisztikus osztályok természetes folytatást jelentenek Fulton után.
