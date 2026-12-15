# 1.19–1.20. – Az első fejezet zárófeladatai

2026. december 15. – a megbeszélés szerkesztett jegyzete.

Az előző két lemma és a ragasztási módszer után ezek a feladatok már nagyrészt következmények. A lényeg nem új integrálási technika, hanem annak felismerése, hogy mit mérnek a periódusok, és mely topológiai akadályok maradnak meg a tartomány módosításakor.

## 1.19. Általánosítás n pontra

Legyen $R$ nyílt téglalap (akár végtelen oldalakkal; például maga a sík), $P_1,\ldots,P_n$ különböző belső pontok, és $\omega$ zárt 1-forma az $U=R\setminus\{P_1,\ldots,P_n\}$ tartományon. Legyen $C_i$ pozitív irányítású, elegendően kis kör $P_i$ körül, amely a többi pontot nem fogja közre, és teljes egészében $R$-ben fekszik.

**Állítás:** $\omega$ pontosan akkor egzakt $U$-n, ha

$$
\int_{C_i}\omega=0\qquad (i=1,\ldots,n).
$$

A szükségesség közvetlenül következik az útfüggetlenségből. Az elégségesség a korábbi egypontos lemmából és a ragasztási lemmából adódik.

### Rövid bizonyítás a síkon – egymást átfedő sávok

1. Válasszunk olyan koordinátarendszert, amelyben a pontok első koordinátái különbözőek. Ez mindig lehetséges, mert csak véges sok vetítési irány kerülendő.
2. Rendezzük a pontokat az első koordinátájuk szerint, és fedjük le a síkot egymást átfedő függőleges nyílt sávokkal (a két szélső sáv félsík), amelyekben egy-egy kivett pont található. A szomszédos sávok metszete legyen pontmentes, összefüggő sáv; a nem szomszédosak ne találkozzanak.
3. Az egypontos lemma minden sávban potenciált ad, mert a megfelelő körperiódus nulla. Ha szükséges, kisebb kört veszünk: a periódus a sugártól független, amíg az annulus pontmentes.
4. A szomszédos potenciálok különbsége a metszeten konstans. Egyenként eltoljuk őket ezekkel a konstansokkal, majd összeragasztjuk.

Kész. Az indukció során nincs újabb akadály: a lefedés láncot alkot, nem ciklust.

Tetszőleges nyílt téglalapra is átvihető az ötlet. Ha forgatás után a téglalap és a sáv metszete nem téglalap, akkor az egypontos lemmát konvex nyílt tartományokra terjesztjük ki: a ponton átmenő négy nyílt félsík tartománnyal vett metszete konvex, a korábbi négy potenciálos ragasztási bizonyítás ugyanúgy működik. Alternatív megoldás: a téglalapot komponensenként sima, irányítástartó diffeomorfizmussal a teljes síkra képezzük, és ott alkalmazzuk a sávos bizonyítást; a zártság, egzaktság és periódusok megmaradnak a visszahúzás alatt.

### Erősebb állítás: a zárt formák teljes felbontása

A $P_i=(x_i,y_i)$ középpontú szögforma:

$$
\omega_i=\frac{-(y-y_i)\,dx+(x-x_i)\,dy}{(x-x_i)^2+(y-y_i)^2}.
$$

Zárt, és $\int_{C_j}\omega_i=2\pi\delta_{ij}$. Ha

$$
c_i=\frac{1}{2\pi}\int_{C_i}\omega,
$$

akkor $\omega-\sum_i c_i\omega_i$ zárt, és minden kis körön nulla a periódusa. Az előző állítás szerint egzakt, tehát

$$
\boxed{\omega=df+\sum_{i=1}^n c_i\omega_i.}
$$

A számok egyértelműek; az $f$ potenciál additív konstans erejéig egyértelmű. A szögformák szerepe tehát az, hogy a nem egzaktság minden lehetséges független akadályát reprezentálják. A későbbi de Rham-jelöléssel $H^1_{\mathrm{dR}}(U)\cong\mathbb R^n$.

## 1.20. Két pont összekötése egy kivett szakasszal

Legyen $P\ne Q$, $L=[P,Q]$ a zárt szakasz, $V=\mathbb R^2\setminus L$. Bizonyítandó, hogy $\eta=\omega_P-\omega_Q$ egzakt $V$-n. Ha $P=Q$, az állítás triviális: $\eta=0$.

### Topológiai bizonyítás

Egy $V$-ben futó zárt görbe $\gamma$ nem választhatja el $P$-t és $Q$-t abban az értelemben, hogy a két ponthoz tartozó körülfordulási szám mindig azonos. A körülfordulási szám lokálisan konstans a görbe képének komplementerében, $L$ pedig összefüggő és nem metszi a görbét. Így

$$
\operatorname{Ind}(\gamma,P)=\operatorname{Ind}(\gamma,Q).
$$

Mivel $\int_\gamma\omega_P=2\pi\operatorname{Ind}(\gamma,P)$,

$$
\int_\gamma\eta=2\pi\bigl(\operatorname{Ind}(\gamma,P)-\operatorname{Ind}(\gamma,Q)\bigr)=0.
$$

Az útfüggetlenségi tétel alapján $\eta$ egzakt. Ez a bizonyítás a körülfordulási szám tulajdonságait használja, amelyek a későbbi fejezetekben kapnak szisztematikus szerepet.

### Challenge: explicit potenciál komplex számokkal

Azonosítsuk a síkot $\mathbb C$-vel, a pontokat $p,q$-val. Lokálisan

$$
\omega_P=\operatorname{Im}\frac{dz}{z-p},\qquad
\omega_Q=\operatorname{Im}\frac{dz}{z-q}.
$$

A hányados $w=(z-p)/(z-q)$ akkor és csak akkor negatív valós, ha $z$ a két pont közötti nyílt szakaszon van. Valóban, $w=-t$ ($t>0$) esetén $z=(p+tq)/(1+t)$. A nullát és a pólust is kivettük, így $w$ a teljes $V$-n elkerüli a nempozitív valós féltengelyt.

Ennélfogva a főágon vett komplex logaritmus mindenütt jól definiált:

$$
\boxed{f(z)=\operatorname{Im}\operatorname{Log}\frac{z-p}{z-q}
=\operatorname{Arg}\frac{z-p}{z-q}.}
$$

Differenciálva:

$$
df=\operatorname{Im}\left(\frac{dz}{z-p}-\frac{dz}{z-q}\right)
=\omega_P-\omega_Q.
$$

Ez önmagában is megoldja a teljes feladatot, körülfordulási szám nélkül. Külön-külön a két valós értékű szögfüggvény nem definiálható folytonosan az egész tartományon; a megfelelően választott szögkülönbség viszont igen.

### Ugyanez csak valós függvényekkel

Orientációtartó merev mozgatással legyen $P=(-a,0)$, $Q=(a,0)$, $a>0$. Jelölje $r_P,r_Q$ a két ponttól mért távolságot. Ekkor

$$
f(x,y)=2\arctan\frac{-2ay}{r_Pr_Q+x^2+y^2-a^2}.
$$

A képlet a komplex hányados argumentumának félszögképlete: annak irányát az $(x^2+y^2-a^2,-2ay)$ vektor adja, amelynek hossza $r_Pr_Q$. A nevező pozitív a kivett szakaszon kívül, ezért az arctangens egyetlen sima ága elég. A szakasz belsejéhez a két oldalról közelítve $f$ határértéke $-\pi$, illetve $+\pi$. Ez nem sérti a folytonosságot, hiszen a szakasz nincs az értelmezési tartományban.

## Miért érdekes ez?

A síkból két pontot kivéve két független periódusunk van. Ha a két pontot összekötő szakaszt is kivesszük, a két független körüljárás közül csak a közös marad. A lyuk nem tűnik el, de a különbségi forma egzakttá válik. A két szingularitás ettől még nem lesz analitikusan megszüntethető!

Kohomológiai nyelven a megszorítás

$$
H^1_{\mathrm{dR}}(\mathbb R^2\setminus\{P,Q\})
\longrightarrow H^1_{\mathrm{dR}}(\mathbb R^2\setminus L)
$$

a szögformák által meghatározott bázisokban a $(c_P,c_Q)\mapsto c_P+c_Q$ leképezés. A magot az $(1,-1)$ generálja.

Általánosabban, legyen $K$ kompakt összefüggő síkbeli halmaz, amely tartalmazza az összes $P_i$ pontot. Ekkor a $\sum_i c_i\omega_i$ forma a $\mathbb R^2\setminus K$ tartományon pontosan akkor egzakt, ha $\sum_i c_i=0$. Minden elkerülő hurok indexe azonos az összes $P_i$-re, a szükségességet pedig a teljes $K$-t körülvevő nagy kör adja. Az állítás az adott szögformák lineáris kombinációjáról szól; nem feltételezünk semmilyen szabályosságot a $K$ határáról.

A fő tanulság: **a zártság lokális analitikus feltétel; az egzaktság globális topológiai kérdés.** A szingularitás nagysága önmagában nem dönti el az egzaktságot. A periódusok mérik a globális akadályokat, a tartomány megszorítása pedig megváltoztathatja, hogy mely akadályok függetlenek.

Ezzel az első fejezet végére értünk. A fenti kohomológiai megfogalmazások előretekintések.
