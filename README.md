# valaszaim

**datum:** 2026. január 22.  

---

---

## 1.

**Valaszom**
1. `display: flex`
2. `flex-direction: row`

**Indoklas**
A column-gap: 20px tulajdonsag csak akkor mukodik ha az elem flexbox vagy grid container. igazabol a dobozok vizszintesen, bal->jobb helyezkednek el ami a flex-direction: row igazabol.

- **display: flex** - ez megcsinalja a flexbox reteget
- **flex-direction: row** - ez pedig elrendezi oket

---

## 2

**Valaszom** `alert((szam%2==0?"Páros":"Páratlan"))`

**Indoklas**
a ternary op syntaxa ugye a T ? true : false, tehát a szam%2 == 0
ellenorzi h a szam paros-e ha igaz akk "paros" kulonben "paratlan"

a tobbiben voltak olyan hibak mint pl hianyzott egy zarojel
forditott volt a logika vagy volt benne nullish op ami nem ternary.

---

## 3

**Valaszom** `target="_blank"`

**Indoklas**
Tanultam LOL

---

## 4

**Valaszaim**
- A: bottom
- B: 0
- C: 0
- D: 20px

**Indoklás**
a bg-position helyes formatuma a: fuggoleges vizszintes, fuggoleges vizszintes
tehat elso: alulrol 20px jobb szeltol 0
masodiknal pedig alul 0, baltol pedig 20px

## 5

**Valaszom** px

**Indoklas**
a px egy abszolut egyseg, fix mindenhol a kepernyon-

---

## 6

**Valaszom** Szerintem mind a 4 helyes

**Indoklas**
Mindegyik blokkszintu vizszintesen kozepre igazitja.

---

## 7

**Valaszaim** .svg & .webp

**Indoklas**
az svg vektor es skalazhato, logoknal szoktak v ikonoknal,
kicsi a merete es webre lett alapbol csinalva.

a webp pedig egy google altal csinalt szarkupac, de igazabol
tenyleg a webre lett csinalva ez is. ja jobb az algoritmusa!

---

## 8

**Valaszom** debugger

**Indoklas**
igazabol... tudom?

---

## 9

**Valaszom** Kek mert az kesobb van

**Indoklas:**

p.b = 0, 1, 1
p.a = ~, ~, ~ (ugyanaz)

ha a sorrend szerint megyunk akkor elsonek lesz a szelektorok erossege,
aztan ha egyenlo akkor a kesobbi fog nyerni viszont ha lett volna !important az bypasselte volna ezt tho viszont nem volt ezert a kessobi nyert!

---

## 10

**Valaszom** object-fit: cover;

**Indoklas:**

az object-fit az img es video meretet szabalyozza, ezert a cover
kitolti a teruletet de megtartja az eredeti meretet es levagja ami kimegy

---

## 11

**Valaszom** Hello Tamás

**Indoklás:**
Nem lattam semmi hibat a kodban.

---

## 12

**Valaszom** Megjelenik a belyeggyujtemeny

**Indoklas**

a defer attr miatt a script async lesz tehat nem blokkolja a 
main threadet, es csak a dom utan fut le viszont a domcontentloaded
elott.

tehat emiatt:

1. eszleli a defert
2. h1 betoltodik a domba
3. lefut a script a defer miatt
4. queryselector megtalalja a h1-et
5. kiirja a szoveget

---

## 13

**Valaszaim (nem emlekszem mar a valaszokra)** 
- a grid szerkezet kialakitasanal
- az 1fr a rendelkezesre allo cuccot 1 aranyu reszet jeloli

**Indoklas**

az fr az egy relativ egyseg es csakis a gridben lehet hasznalni

---

## 14

**Valaszom** `::first-letter`

**Indoklás:**
Mert ezt egy 5 eves is tudna ha tudna angolul.

---

## 15

**Valaszom** outline

**Indoklás:**

az outline nem foglal helyet es a borderen kivul van

a border az az elem meretet is valtoztatja
a box-shadow az arnyek xdd
margin az tavolsag nem vmi keret
az outset pedig egy border-style nem pedig egy property

---

## 16

**Valaszaim**
- Liveserveres
- webszerveres

**Indoklas**

a /doboz.png egy abszolut root-relative path ezert a / a szerver rootjat jelenti nem pedig a fajlrendszeret.

---

## 17

**Valaszom** #url

**Indoklas**

Mert tudom!

---

## 18

**Valaszaim**
- h1: 120px
- h2: 90px

**Indoklas**

a root meret az 30px
a header az 2rem (2 * 30 = 60)
hgroup az initial tehat visszaalitja, ezert 60
h1 = 2 * 60px = 120px
h2 = 1.5 * 60px = 90px

---

## 19

**Valaszom** Nem emlekszem mar semennyire erre

**Indoklas**

.

---

## 20

**Valasz** span

**Indoklas**

a span az egy inline elem tehat ha display: inline-block akkor szekresztheto a merete

---

## 21

**Valaszom** Hamis

**Indoklas**

mert a css prepocesszor nem tudja runtimeban visszaforditani a valtozot
egy annotationbe. sassbe megy btw

---

## 22

**Valaszok** Nem emlekszem

**Indoklas**

.

---

## 23

**Valaszom** `^=`

**Indoklas**

igazabol ez a megfeleloje a #startsWithnek.

---
