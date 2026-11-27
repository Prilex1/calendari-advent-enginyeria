# 🎄 Calendari d'Advent d'Enginyeria · Edició Tió de Nadal

Aplicació web estàtica (un únic fitxer `index.html`, llesta per a **GitHub Pages**) amb **41 dies de micro-reptes** (de l'**1 de desembre de 2026** al **10 de gener de 2027**) repartits en les 5 assignatures del curs:
* 🔥 **Termo** (Termodinàmica)
* 🏗️ **EM** (Estructures i Materials)
* 〰️ **PDS** (Processat del Senyal)
* 🧮 **MN** (Mètodes Numèrics)
* ⚡ **Electrònica**

---

## 🚀 1. Com afegir els exercicis de cada dia (Sistema replicable)

Dins de `index.html`, busca l'objecte `REPTES_DATA` (secció `3. BANC D'EXERCICIS PER DIA`). Per crear qualsevol dia nou només has de fer servir dues funcions helper molt curtes:

* **`repte(assignatura, enunciat, resposta, pista, solucio)`**: Per a **dies normals** (exercicis de 8–10 minuts).
* **`expres(assignatura, enunciat, resposta, pista, solucio)`**: Per a **dies festius** (`24, 25, 26 de desembre` i `1, 5, 6 de gener`, preguntes ràpides d'1–2 minuts).

### Plantilla llesta per copiar i enganxar

```javascript
"2026-12-03": [
  repte(
    "Termo",
    "Enunciat amb fórmules LaTeX entre $...$ o $$...$$.",
    { nums: [120.5, 45.2], tol: 0.03, exemple: "Ex: P2 = 120.5 kPa, w = 45.2 kJ/kg" },
    "Text de la pista (resta 50 punts si es demana).",
    "Resolució pas a pas que apareix un cop validat l'exercici."
  ),
  repte(
    "EM",
    "Enunciat d'Estructures i Materials...",
    { nums: [15.4], exemple: "Ex: 15.4 kNm" },
    "Pista...",
    "Solució..."
  ),
  repte(
    "PDS",
    "Enunciat de Processat del Senyal...",
    { nums: [-1, 0.5], paraules: ["estable"], exemple: "Ex: zero -1, pol 0.5, estable" },
    "Pista...",
    "Solució..."
  ),
  repte(
    "MN",
    "Enunciat de Mètodes Numèrics...",
    { nums: [0.333], tol: 0.01, exemple: "Ex: 0.333" },
    "Pista...",
    "Solució..."
  ),
  repte(
    "Electronica",
    "Enunciat d'Electrònica...",
    { nums: [4.7], exemple: "Ex: 4.7 kOhms" },
    "Pista...",
    "Solució..."
  )
],
```

### Opcions de l'objecte `resposta`
| Camp | Tipus | Descripció |
| :--- | :--- | :--- |
| `nums` | `Array<number>` | Llista de valors numèrics que han d'aparèixer a la resposta de l'usuari (en qualsevol ordre i amb o sense unitats). |
| `paraules` | `Array<string>` | Arrels de paraules clau obligatòries (ignora majúscules i accents; ex: `"bisecc"` accepta *bisecció* i *biseccio*). |
| `tol` | `number` | Tolerància relativa (per defecte `0.03`, és a dir, **±3%**). |
| `exemple` | `string` | Text orientatiu que es mostra dins el camp de resposta (`placeholder`). |

> **Nota sobre LaTeX dins JavaScript:** Com que les cadenes estan entre cometes dobles `"..."`, totes les barres invertides de LaTeX s'han d'escriure dobles: `\\frac{1}{2}`, `\\text{kJ}`, `\\Omega`, etc.

---

## 🎯 2. Regles de validació i puntuació

* **Màxim per exercici:** **200 punts** (1.000 punts/dia · 41.000 punts globals).
* **Penalitzacions:**
  * Demanar pista: **-50 pts**.
  * Cada intent fallit: **-25 pts** (mínim garantit de **50 pts** si s'acaba resolent).
  * Desplegar la solució sense resoldre'l: **0 pts**.
* **Formats acceptats:** Comes o punts decimals (`3,14` o `3.14`), múltiples valors separats per espais o comes, notació científica (`1.5e-4`, `1.5·10^-4`, `1.5x10^-4`) i fraccions expressades en decimal amb **3 xifres de precisió** (`0.333`, `0.667`).

---

## 🏆 3. Configuració del Rànquing Multijugador (10 amics)

Per competir tots 10 amics en temps real sense muntar cap servidor:

1. Un membre del grup crea a GitHub un **Personal Access Token (Classic)** marcant únicament el permís **`gist`**.
2. Obre la web per primera vegada, introdueix el seu **Nom**, enganxa el **Token** i deixa l'**ID del Gist en blanc**. La web crearà automàticament el fitxer compartit `advent_group_progress.json` i mostrarà l'**ID del Gist**.
3. Passa el **Token** i l'**ID del Gist** al grup de WhatsApp.
4. La resta d'amics entren a la web, posen el seu **Nom**, el **Token** i l'**ID del Gist**.
   * Si un jugador entra des d'un altre dispositiu (mòbil/ordinador) amb el **mateix nom**, la web fusiona i recupera automàticament el seu progrés i puntuació.
   * Per fer proves locals abans de crear el Gist, es pot escriure **`1234`** al camp del Token.

---

## 📦 4. Checklist abans de publicar a GitHub Pages

1. Puja `index.html` (i opcionalment aquest `README.md`) a un repositori de GitHub i activa **Settings $\rightarrow$ Pages $\rightarrow$ Branch: `main`**.
2. Quan hagis acabat de provar tots els dies, recorda canviar a `index.html`:
   * `let previewMode = false;` (perquè les caselles s'obrin dia a dia segons la data real).
   * Opcionalment, elimina o amaga el bloc interruptor `Mode Vista Prèvia [DEV]` de la capçalera.