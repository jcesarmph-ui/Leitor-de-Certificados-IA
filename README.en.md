<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.md">
    <img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/>
  </a>
</p>

---

<img width="100%" src="docs/img/lc_en_hero.svg" alt="Certificate Reader"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Every+table+point+gets+a+check%3BReads+digital+and+scanned+PDFs+with+OCR%3BChecks+the+validity+of+the+standards%3BLearns+from+every+correction" alt=""/>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/Machine_Learning-8A2BE2?style=for-the-badge&logo=databricks&logoColor=white" alt="Machine Learning"/>
  <img src="https://img.shields.io/badge/OCR-555555?style=for-the-badge&logo=googledocs&logoColor=white" alt="OCR"/>
  <img src="https://img.shields.io/badge/PySide6_(Qt)-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/area-metrology_and_quality-blue?style=flat-square" alt="Area"/>
  <img src="https://img.shields.io/badge/type-machine_learning-purple?style=flat-square" alt="Type"/>
  <img src="https://img.shields.io/badge/data-100%25_fictitious-brightgreen?style=flat-square" alt="Data"/>
  <img src="https://img.shields.io/badge/cost-free_and_local-success?style=flat-square" alt="Cost"/>
  <img src="https://img.shields.io/badge/status-in_use_in_the_calibration_system-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/app_language-Portuguese-green?style=flat-square" alt="App language"/>
</p>

<p align="center">
  <b>Machine learning</b> study project: a model that reads <b>calibration certificates in PDF</b> (digital or
  scanned), finds the important data and checks whether the instrument is within the calibration plan's
  tolerance, taking measurement uncertainty into account.
</p>

<p align="center">
  ✅ <b>In operation</b> inside the <a href="https://github.com/jcesarmph-ui/Gestao-de-Calibracao">Calibration
  Management System</a> (version 1.4.0): when a calibration is recorded, the <b>"Fill in the points with AI"</b>
  button reads the certificate and fills in the points automatically; the user checks and saves.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-screens">Screens</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-fictitious-data">Fictitious data</a> •
  <a href="#-fictitious-certificates">Fictitious certificates</a> •
  <a href="#️-reading-the-pdf">Reading the PDF</a> •
  <a href="#-machine-learning">Machine learning</a> •
  <a href="#-checking-against-the-plan">Checking</a> •
  <a href="#-reference-standard-validity">Standards</a> •
  <a href="#-learning-from-use">Learning from use</a> •
  <a href="#️-technologies">Technologies</a> •
  <a href="#️-roadmap">Roadmap</a>
</p>

---

<img width="100%" src="docs/img/lc_en_sec_1.svg" alt=""/>

## 📌 Overview

This project grew out of the [**Calibration Management System**](https://github.com/jcesarmph-ui/Gestao-de-Calibracao),
a desktop application in corporate use. There, each calibration is typed in by hand from the laboratory's
certificate. This project's question is: **can a free AI, running on the computer itself, read the certificate and
check it on its own?**

It is a project to **learn and show the learning**: each stage measures the model's accuracy and records what
improved, even when it gets things wrong.

> [!NOTE]
> The certificates and the application interface are in Portuguese, since they come from Brazilian calibration
> laboratories. Labels from certificates appear below in quotes, with a translation where helpful.

| ❌ Problem | 💡 Solution | ✅ Expected result |
|---|---|---|
| Typing in every point of the certificate is slow and error-prone. | **Machine learning** model that finds the certificate number, date, laboratory and measured points. | Data extracted automatically, with **measured accuracy**. |
| Certificates arrive as digital PDFs **and** scans. | Two paths: text straight from the PDF and **OCR** (reading the image). | Compare the accuracy of each type. |
| Checking conformity requires taking the uncertainty (U) into account. | Evaluation rule: `error ± U` within the tolerance. | Suggested verdict point by point. |
| An expired laboratory reference standard invalidates the calibration, and that goes unnoticed. | The model reads the **reference standards** table and the calibration date. | A standard expired on the calibration date makes the verdict **pending**. |
| Paid AI and sending documents to the cloud. | **scikit-learn** and OCR that are **local and free**. | No data leaves the computer, zero cost. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Certificate Reader))
    Training data
      Fictitious certificates
      Several made-up laboratories
      Digital and scanned
      Answer key
    Reading
      PDF text
      OCR
    Machine learning
      scikit-learn
      Train and test
      Measured accuracy
    Checking
      Tolerance
      Uncertainty U
      Reference standard validity
      Suggested verdict
```

---

<img width="100%" src="docs/img/lc_en_sec_2.svg" alt=""/>

## ⏱️ Impact: Before × After

| Task | ⏳ Before | ⚡ After | 📉 Gain |
|---|---|---|---|
| Critical review of one calibration certificate | ~6 min | ~30 s | ≈ **92%** less time (12× faster) |

> [!NOTE]
> Times are **estimated averages** per task.

---

<img width="100%" src="docs/img/lc_en_sec_3.svg" alt=""/>

## 📸 Screens

> [!NOTE]
> All screenshots use **100% fictitious certificates, plans and model**, created from scratch just for the
> screenshots. No real data appears here.

<p align="center">
  <img width="100%" src="docs/img/lc_en_tela_1.svg" alt="Certificate checked: pass"/><br/>
  <img width="100%" src="docs/telas/01_aprovado.png" alt="Certificate checked: pass"/><br/>
  <sub><i>A certificate the model has never seen: each row of the table gets a check mark, and the panel shows the code found, the range (read × plan) and the error ± U × tolerance calculation.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/lc_en_tela_2.svg" alt="Analyzing"/><br/>
  <img width="100%" src="docs/telas/02_analisando.png" alt="Analyzing"/><br/>
  <sub><i>Analyzing a scan: an "X-ray" band sweeps the page while the OCR reads; it can be canceled.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/lc_en_tela_3.svg" alt="Point calculation"/><br/>
  <img width="100%" src="docs/telas/03_conta_do_ponto.png" alt="Point calculation"/><br/>
  <sub><i>Click a point: the full calculation and the model's confidence in each number.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/lc_en_tela_4.svg" alt="Fail"/><br/>
  <img width="100%" src="docs/telas/04_reprovado_escaneado.png" alt="Fail"/><br/>
  <sub><i>Scan with points outside the tolerance: red ✗ on the page and in the table.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/lc_en_tela_5.svg" alt="Correct"/><br/>
  <img width="100%" src="docs/telas/05_corrigir.png" alt="Correct"/><br/>
  <sub><i>Correct mode: clicking a word corrects its label or text; what cannot be read (e.g., a handwritten code) can be typed in by hand.</i></sub>
</p>

<details>
<summary><b>🖼️ 1 more screens in large size</b></summary>

<p align="center">
  <img width="100%" src="docs/img/lc_en_tela_6.svg" alt="Expired reference standard"/><br/>
  <img width="100%" src="docs/telas/06_padrao_vencido.png" alt="Expired reference standard"/><br/>
  <sub><i>Version 0.8.0: the points pass, but a reference standard had expired on the calibration date: red ✗ on the standard (page and "Standards" box), reason in red and verdict pending.</i></sub>
</p>

</details>


  

<img width="100%" src="docs/img/lc_en_sec_4.svg" alt=""/>

## 🧠 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    PDF["📄 Certificate<br/>(PDF)"] --> T{"Has text?"}
    T -->|"Yes (digital)"| X["Text directly"]
    T -->|"No (scanned)"| O["OCR"]
    X --> M["🤖 ML model<br/>finds the fields"]
    O --> M
    M --> C["📐 Checks against the plan<br/>error ± U within tolerance?"]
    C --> R["✅ / ❌ per point"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class PDF cor0
    class T cor1
    class X cor2
    class O cor3
    class M cor4
    class C cor5
    class R cor6
```

A machine learning model **learns from examples that have answers**. That is why the project starts by generating
fictitious certificates together with the **answer key** (what the model should find). Part of them is used to
**train**; the other part, which the model has never seen, is used to **test** and measure the real accuracy.

<img width="100%" src="docs/img/lc_en_sec_5.svg" alt=""/>

## 🔒 Fictitious data

> [!IMPORTANT]
> This repository is public and **contains no real certificate**. All certificates, laboratories, instruments,
> numbers and people that appear here are **made up** by the project itself. Tests with real certificates happen
> only locally, outside the repository, and only the **accuracy figures** appear here.

<img width="100%" src="docs/img/lc_en_sec_6.svg" alt=""/>

## 🧾 Fictitious certificates

The first step was to build a **generator of made-up certificates**: the model only learns from examples that have
the right answer, and real certificates cannot appear here. Each generated certificate comes out as **three
files**: the **digital** PDF, the same certificate **"scanned"** and the **answer key**.

**Five made-up laboratories**, each with its own way of laying out the page, so that the model learns what each
piece of information **is**, rather than memorizing where it sits (a **sixth**, with the "Maximum Error" and
"Acceptance criterion" columns, was added in version 0.7.0):

<p align="center">
  <img src="docs/figuras/laboratorios.png" alt="Top of a fictitious certificate from each of the five made-up laboratories" width="100%"/>
</p>

| What changes from one laboratory to another | Examples |
|---|---|
| Name of each field | "Data da calibração", "Calibrado em", "DATA CALIBRACAO", "Calibration date" |
| Column names and order | "Valor indicado", "VI", "LEITURA", "Medido" (indicated/read/measured value), and the reading sometimes comes before the reference |
| Date format | 09/03/2026 · 9 de março de 2026 · 09.03.2026 · 2026-03-09 · 09/mar/2026 |
| Numbers | decimal comma or point; error with or without "+"; k factor in the table or only in the notes |
| Appearance | three fonts, three headers, fields as a list or in a box, slightly randomized position |

**Digital × scanned.** Many certificates arrive scanned: they are just a picture of the page, with no text inside
the PDF. The generator imitates a scanner (slightly skewed page, paper noise, blur and JPEG compression) to also
train and measure OCR reading:

<p align="center">
  <img src="docs/figuras/digital_x_escaneado.png" alt="The same fictitious certificate in the digital and the scanned version" width="100%"/>
</p>

**The answer key.** For each important piece of information, the answer key stores **the right value and the box
where it sits on the page**, also in the skewed version. That is what the model is taught and corrected with:

<p align="center">
  <img src="docs/figuras/gabarito.png" alt="Scanned certificate with the answer key boxes colored by type of information" width="70%"/>
</p>

<details>
<summary><b>How the generator guarantees the answer key is right</b></summary>

- Automated tests open each digital PDF and check that the text **inside each box** is exactly the annotated
  answer.
- For the scanned version, they check that the PDF **has no text at all** (image only) and that there is ink inside
  the rotated boxes, meaning the boxes followed the page's rotation.
- Consistent points: error = found − nominal; the first and last points are the start and end of the range; the
  ones in between are "round" values, as on a real certificate.
- Each certificate has its own **seed**: generating it again produces exactly the same file, so trainings can be
  repeated and results compared fairly.
- Ready-made examples (one per laboratory) in [`exemplos/`](exemplos/).

</details>

<img width="100%" src="docs/img/lc_en_sec_7.svg" alt=""/>

## 👁️ Reading the PDF

The second stage turns any PDF into a **list of words with their positions** (in the same units as the answer
key), identical in both cases, so the machine learning in the next stage does not need to know where the word came
from. The program chooses the path **page by page**:

| Path | How it reads | Accuracy* | Time per certificate |
|---|---|---|---|
| 📄 **Digital** | Text and position straight from inside the PDF | **100%** (1,525 of 1,525) | 0.01 s |
| 🖼️ **Scanned** | Local **OCR** (RapidOCR): finds the lines in the image and reads the letters | **98.1%** (1,496 of 1,525) | about 5 s |

<sub>*Answer key items read without any error, on 30 fictitious certificates.</sub>

With OCR, each word keeps its **confidence** (green = high certainty, yellow = doubt, red = low certainty). The
remaining errors are almost all small numbers in the table (the comma read as an apostrophe) and the laboratory
name stuck to the address:

<p align="center">
  <img src="docs/figuras/leitura_ocr.png" alt="Scanned fictitious certificate with what the OCR read, colored by confidence" width="70%"/>
</p>

> [!NOTE]
> The fictitious scans are cleaner than real ones: in a test with a real scan, the average OCR confidence was well
> below that of the fictitious ones. That is why the generator imitates a worse scanner (150 dpi, more noise), and
> stage 5 will show the real accuracy, without hiding the difference.

<img width="100%" src="docs/img/lc_en_sec_8.svg" alt=""/>

## 🤖 Machine learning

The model receives the list of words from the previous stage and learns to say **what each word is** (certificate
number, date, laboratory, value of each point…). It does not see the page: it receives **clues**, such as how the
word is written, what is next to it and above it (the column title) and what the numbers do in the table (the
*error* is *found − nominal*, the *nominal* increases and is "round", *k* is the same on every row). The position on
the page is only a weak clue, because each laboratory lays out the page differently.

**How do we know it learned?** By measuring on certificates the model **has never seen**, and the difference
between the tests is what shows whether it understood or memorized:

| Test | Correct words | Correct whole fields |
|---|---|---|
| New certificates from laboratories already seen | 100% | 100% |
| 🔎 **Laboratory the model has never seen** (trains on 4, tests on the 5th) | **80.4%** | **73.2%** |
| Scan read by OCR (trained on digital only) | 99.1% | 98.1% |

<sub>Average over the 5 fictitious laboratories; 150 certificates. Whole field correct = every word in the answer
key box with the right label.</sub>

> [!NOTE]
> The test that matters is the new laboratory. The first model scored 100% on the laboratories it already knew and
> only **76.7%** of the words (**54.2%** of the fields) on the new laboratory: it was memorizing more than
> understanding. The numeric and character-fragment clues raised that number without changing the test. What it
> still gets wrong are structures no training laboratory had; the cure is **more variety**: each new type of
> certificate goes into training and the model is measured again.

<img width="100%" src="docs/img/lc_en_sec_9.svg" alt=""/>

## ✅ Checking against the plan

With the fields read, the program finds the instrument in the calibration plan, calculates each point's
**error ± U** and gives the verdict. The rule is the same as in the calibration system; the plan is read for
reference only. **When in doubt, the verdict stays "pending"**: better to ask for a check than to get it wrong.
The **range** read is also compared with the one in the registry (minimum and maximum): if it differs, or if it
cannot be compared, a yellow warning appears; the verdict still comes from the tolerance.

<details>
<summary><b>What's new in version 0.7.0 for checking</b></summary>

- **Registry × certificate comparison** in the Instrument panel: code, type, manufacturer, range and resolution side
  by side, with a green check when they match and a yellow "does not match" when they don't. **Informational
  only**: a letter read differently never fails a certificate.
- The laboratory's **acceptance criterion ±** compared with the plan's tolerance: if different, a yellow warning
  (the laboratory judged with a different yardstick); the verdict does not change.
- **Error ± U the same as in the calibration system**: the side closest to the tolerance (error −1 and U 1 → **−2**,
  not 0); "± U" only when the error is zero.
- **Repeated points in the plan** (e.g., a protractor with 0° and 90° in each quadrant; a valve with three 8 bar
  openings) matched in order with those on the certificate.
- When the model labels **two numbers on the same row with the same label**, the one with the higher confidence
  wins, and for the nominal, the one that exists in the plan.
</details>

<details>
<summary><b>What's new in version 0.9.0: calculation check and protractor</b></summary>

- **A number only counts if the calculation closes**: the error must match "found − nominal" (with either sign,
  since some laboratories write "Instrument − Reference") and, when the certificate shows "Maximum Error",
  |error| + U must equal that value. If it does not close even when swapping the columns, the point is **not
  evaluated** and the verdict is **pending**: the program never passes or fails with a number that does not close.
  This fixed a protractor that was **failing by mistake** (the quadrant number, 1-2-3-4, had been read as the error).
- **Degrees and minutes**: "14°59'" is read as an angle; the calculation is done in degrees and the screen shows
  it as on the certificate (90°00', error 0°04').
- **Code with fewer zeros** ("GON-02" × "GON-002") finds the instrument; if two are possible, the only one whose
  plan has **the same nominal points** as the certificate wins.
- The program **retrains itself** when the saved model falls behind the corrections.
- Long lists of warnings get **their own scroll bar** and no longer hide the points table.
</details>

<details>
<summary><b>What's new in version 0.10.0: analysis log</b></summary>

- **Record**: each analysis can be saved to a log (who, on which computer, when, what was read, the verdict and what
  was corrected), opened by a discreet icon in the top corner, with a **Recycle bin** (restore or delete
  permanently) and export to a **spreadsheet**.
- **A correction only teaches once it is recorded**: a test or a correction made by mistake does not enter the
  learning; sending it to the Recycle bin removes it from training, and the model relearns on its own.
- **Unit on each value** of the checked points (mm, °, kgf…), in the table and in the comparison box.
- **Dragging the PDF** works anywhere in the window, including on top of the page.
</details>

<details>
<summary><b>What's new in version 0.13.0: ready to join the calibration system</b></summary>

- The reader becomes a **component of the calibration system**: the user reads the certificate, checks it and
  decides, and the system **fills in the calibration automatically**, without typing point by point.
- Each checked point comes out with the **plan row** it belongs to, with the value found, the error, the
  uncertainty and the result, plus the date, the reference standards, the decision and the stamped PDF.
- **A single learning for everyone**: anyone's corrections teach the same model.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    S[Calibration system] -- opens the PDF --> L[Reader]
    L -- checks and the user decides --> R[Output: points + decision + PDF]
    R -- fills in --> S
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class S cor0
    class L cor1
    class R cor2
```
</details>

<details>
<summary><b>What's new in version 0.12.0: certificates with more than one page</b></summary>

- **Reads only the pages needed**: always the 1st; another page is only added if it brings **points or reference
  standards** that were missing (e.g., the list of standards on page 2). A page with only notes, remarks or a
  signature is left out, and the (slow) OCR does not even run on it.
- The pages used appear **one below the other** on screen; one page fits, and the others scroll.
- The model still looks at **each page separately**, the way it learned.
- In the recorded PDF, each check mark goes on the **right page**.
- **Standards from the table**: the program finds the "Validade" (validity) column and only needs to know **how
  many standards there are** (one row per standard) and whether **each validity is current** on the calibration
  date; the standard's code does not matter. It also understands validities such as "fev/30" and "02/30".

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    F1[Page 1] --> P{Point or standard<br/>missing?}
    P -- no --> C[Check]
    P -- yes --> F2[Next page]
    F2 --> T{Does it bring what<br/>was missing?}
    T -- yes --> J[Append below] --> P
    T -- no --> P
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class F1 cor0
    class P cor1
    class C cor2
    class F2 cor3
    class T cor4
    class J cor5
```
</details>

<details>
<summary><b>What's new in version 0.11.0: final approval with a digital stamp</b></summary>

- **The reader points out, the person decides**: the program analyzes and flags every nonconformity (calculation
  that does not close, standard outside the plan's range) and the person in charge decides **when recording**:
  **Approve certificate** or **Reject certificate**, entering name, employee ID and date.
- **Digital stamp** instead of the paper stamp: the same text ("ESTE CERTIFICADO FOI ANALISADO CRITICAMENTE E
  CONSIDERADO: ( X ) APROVADO" or "( X ) REPROVADO", i.e., "this certificate was critically analyzed and considered
  approved/rejected"), in high definition, placed automatically in a blank area of the page. Approved: all check
  marks turn green; rejected: the check marks stay as the reader saw them. The original PDF is never changed: the
  stamp goes on a copy.
- **The checks on the PDF**: when recording, the program saves a copy of the certificate with the same ✓ marks
  shown on screen (instrument information, standard validity and each point), so an audit can see exactly what was
  checked.
- The log stores the **AI verdict and the approval** separately (who approved, when, on which computer); a decision
  made by accident can be deleted.
- **Ignore pending item**: each yellow warning has an "IGNORE PENDING ITEM" button; with all of them ignored (and no
  red problem), pending counts as approved. What was ignored stays in the log and can be undone.
- **Hardness tester**: the plan point can be an **interval on a scale** ("67 a 80 HR15T"); the certificate's
  reference must be inside it, and each value is shown with its scale.
</details>

| Test (150 fictitious certificates) | Correct verdicts | Pending | Wrong decision |
|---|---|---|---|
| Digital, new certificates | 30 of 30 | 0 | 0 |
| Scanned via OCR | 23 of 30 | 6 | 1 |
| 🔎 Laboratory never seen | from 0% to 98% | most in the worst cases | 0 |

> [!NOTE]
> The model does not need to be an expert on every kind of certificate in advance. The idea is **learning from
> use**: real certificates come in, the person corrects what was misread and the model is retrained, so accuracy
> rises over time.

<img width="100%" src="docs/img/lc_en_sec_10.svg" alt=""/>

## 📅 Reference standard validity

Every certificate lists the **reference standards** the laboratory used. If any was **expired on the calibration
date**, the measurement loses its traceability, even with every point within tolerance. In version **0.8.0** the
model learned to find the standards table (code and validity) and the calibration date, and the check looks at each
standard ([ADR 0010](docs/decisoes/0010-validade-dos-padroes.md), in Portuguese):

| Situation | What happens |
|---|---|
| ✓ Standard current | Green on the page and in the table. A validity of "07/2026" covers the **whole month** (until 07/31). |
| ✗ Standard expired and points passed | Verdict **PENDING**: someone looks before accepting. Reason in red. |
| ✗ Standard expired and points failed | Stays **FAILED**, with both reasons in red. |
| ! Validity or date not read | Yellow warning saying what to check and verdict **PENDING** (failed stays failed). |

Real laboratories write this table in very different ways, and with **traps**: the certificate's own "Validity" at
the top of the page and the standard's own "Calibration date" are not what is being looked for. The 6 made-up
laboratories got varied standards tables, with the same traps, and about 1 in 8 with an expired standard.

**Measured on fictitious certificates** (150 made-up ones, made-up plan; the program knows the right answer for
each):

| Group | Correct verdicts | Wrong decision | All standards correct |
|---|---|---|---|
| Digital, known laboratories | **29 of 30** (1 pending) | **0** | **28 of 30** |
| Scanned (OCR) | **26 of 30** (4 pending) | **0** | 19 of 30 |
| Laboratory never seen (6, one at a time) | 73 of 150 (77 pending) | **0** | 21 of 150 |

<sub>On a laboratory it has never seen, the model almost never finds the standards table. That is why an unread
validity becomes a **yellow warning and a PENDING verdict**: the program would rather say "check this" than approve
without knowing. In a first version it only warned, and a certificate with an expired standard was approved (119
of 150 correct, **1 wrong decision**); with the new rule, **no wrong decisions**. The way to clear the pending
items is **learning from use** (below): with corrected real certificates from the main laboratory, standards reach
**100%**.</sub>

<img width="100%" src="docs/img/lc_en_sec_11.svg" alt=""/>

## 🌱 Learning from use

The model does not need to know every kind of certificate in advance. The person opens a real certificate, sees what
the program read (each word with the model's **confidence**), **corrects** what is wrong and the model is
**retrained** with the correction. Each corrected real certificate counts as five fictitious ones in training.

**Measured with "leave one out"**: train without one real certificate and test on it. What matters for comparing
with the plan: code, range and the points (nominal, found, error and uncertainty):

| Corrected real certificates in training | Essential fields correct (0.6.0) | "False positives" (0.6.0) | **Essential fields correct (0.7.0)** | **"False positives" (0.7.0)** |
|---|---|---|---|---|
| none (fictitious only) | 70.2% | 75 | **83.7%** | 59 |
| 1 | 83.0% | 39 | **83.4%** | 35 |
| 2 | 89.2% | 32 | **88.4%** | 30 |
| 3 | 91.5% | 30 | **92.8%** | 29 |

<sub>Average over the 4 real certificates, each one left out; only the figures go to GitHub. "False positives" =
ordinary words labeled as data, per certificate.</sub>

Version **0.7.0** added a **sixth made-up laboratory** with the **"Maximum Error"** (|error| + U) and **"Acceptance
criterion ±"** columns, which the model used to confuse with the uncertainty, plus a new clue for the model: "is
this number |error| + U?". Result: with the real certificate that has these columns left out, the model gets
**100%** of them right learning **from fictitious data only**, and the essential fields, with fictitious data only,
rose from **70.2% to 83.7%** ([ADR 0009](docs/decisoes/0009-erro-maximo-e-criterio-de-aceitacao.md), in
Portuguese).

### 🧪 Proof that it learns (0.9.0, 11 real certificates)

The question is simple: **the more corrected real certificates, the better it does on a certificate it has never
seen?** To answer without cheating, each real certificate is **hidden** from training and used only as the test;
the model trains with 0, 1, 2, 4, 8 and 10 of the other real ones and reads the hidden one. This is repeated for
each one and averaged.

Almost all day-to-day certificates come from the same laboratory (calipers, ruler, safety valve, protractors, one of
them in degrees and minutes, and one scan), so it comes first:

| Corrected real certificates in training | **Essential fields correct** | **Standards correct** | "False positives" |
|---|---|---|---|
| none (fictitious only) | 77.4% | 74.8% | 18 |
| 1 | 84.5% | 93.5% | 11 |
| 2 | 88.2% | 99.7% | 8 |
| 4 | 91.1% | **100%** | 4 |
| 8 | 94.4% | **100%** | 2 |
| 10 | **96.2%** | **100%** | **1** |

<sub>Average over 9 real certificates from that laboratory, each hidden from training (up to 6 random combinations
per quantity). Only the figures go to GitHub.</sub>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
xychart-beta
    title "Essential fields correct x corrected real certificates"
    x-axis ["0", "1", "2", "4", "8", "10"]
    y-axis "accuracy (%)" 70 --> 100
    line [77.4, 84.5, 88.2, 91.1, 94.4, 96.2]
```

For the laboratories that appear rarely (one certificate each) the curve also rises: scales **69.6% → 82.6%** and
hardness tester **76.9% → 94.9%** on essential fields. Average over the 11 real ones: **76.6% → 94.9%**.

The first real certificates give the biggest jump; after that the curve keeps rising, more slowly. An example of
what a single certificate teaches: the protractor in **degrees and minutes** ("14°59'"), hidden from training, was
at **11%** with the other real ones; after the model got the clue "degrees and minutes is a number", it went to
**100%**.

<details>
<summary>📜 The proof in version 0.8.0 (5 real certificates)</summary>

The question is simple: **the more corrected real certificates, the better it does on a certificate it has never
seen?** To answer without cheating, each real certificate is **hidden** from training and used only as the test;
the model trains with 0, 1, 2, 3 and 4 of the other real ones and reads the hidden one. This is repeated for each of
the 5 and averaged.

Almost all day-to-day certificates come from the same laboratory, so it comes first:

| Corrected real certificates in training | **Essential fields correct** | **Standards correct** | "False positives" |
|---|---|---|---|
| none (fictitious only) | 85.0% | 87.4% | 18 |
| 1 | 91.5% | 93.8% | 10 |
| 2 | 95.0% | 97.9% | 4 |
| 3 | 98.2% | **100%** | 3 |
| 4 | **100%** | **100%** | 3 |

<sub>Average over 3 real certificates from that laboratory (2 digital and 1 scanned), each hidden from training.
Since they come from the same laboratory, one helps the other, which is exactly what happens in use. Only the
figures go to GitHub.</sub>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
xychart-beta
    title "Essential fields correct x corrected real certificates"
    x-axis ["0", "1", "2", "3", "4"]
    y-axis "accuracy (%)" 80 --> 100
    line [85.0, 91.5, 95.0, 98.2, 100]
```

For the laboratories that appear rarely the curve also rises, more slowly: scales **69.6% → 87.0%** and hardness
tester **76.9% → 94.9%** on essential fields. Average over the 5 real ones: **80.3% → 96.4%**. Finding the standards
for those two is still weak (each writes the table in its own way and there is only one certificate from each), so
when it cannot read the validity, the program warns in yellow and leaves the verdict **PENDING** instead of
approving on its own.

</details>

> [!NOTE]
> Measuring also found a reading defect: the "ESTE CERTIFICADO FOI ANALISADO" stamp was fooling the upside-down page
> detection. After the fix, that scan went from ~30% to 96%.

<img width="100%" src="docs/img/lc_en_sec_12.svg" alt=""/>

## 🔏 Digital signature of the approved PDF

On approval, the PDF comes out **stamped and sealed**: a fingerprint (hash) of the whole file is signed and stored
inside the PDF itself. If the file is changed afterwards, Adobe Reader warns that "the document has been modified".
The certificate is self-issued (free, created once, kept out of Git): it proves the PDF was not changed, with no
legal validity outside the company. (0.14.0)

<img width="100%" src="docs/img/lc_en_sec_13.svg" alt=""/>

## 🛠️ Technologies

| Technology | Use in the project |
|---|---|
| Python | Language for the whole project. |
| scikit-learn | Machine learning model (logistic regression): learns what each word is. Free, runs on the computer. |
| reportlab | Writes the digital PDFs of the fictitious certificates. |
| pypdfium2 | Turns the PDF into an image (for the "scan") and reads the PDF's text. |
| Pillow | Imitates the scanner: rotation, noise, blur and JPEG compression. |
| RapidOCR (ONNX) | Local, free OCR: reads the scanned certificates word by word, with the confidence of each one. |
| pyHanko | Digital signature of the approved PDF (tamper seal), with a self-issued certificate. |
| PySide6 (Qt) | Desktop interface: the page with the check marks, the verdict, on-screen correction and one-click retraining. |
| pytest + ruff | Automated tests with fictitious certificates and code standardization. |
| Git + GitHub | One branch and one pull request per stage; decisions recorded in ADRs. |
| Claude Code | AI-assisted development, with the author defining and approving each stage. |

Architecture decisions (in Portuguese): [`docs/decisoes/`](docs/decisoes/).

<img width="100%" src="docs/img/lc_en_sec_14.svg" alt=""/>

## 🗺️ Roadmap

- [x] Stage 0: Foundation (structure, version, tests, architecture decisions)
- [x] Stage 1: Fictitious certificate generator (5 laboratories, digital and "scanned") with an annotated answer key
- [x] Stage 2: Reading the PDF: direct text and OCR (words with position and confidence)
- [x] Stage 3: Machine learning: finding the fields; accuracy measured on train × test and on a laboratory the model
  has never seen
- [x] Stage 4: Checking against the plan: error ± U within the tolerance (verdict only when certain)
- [x] Learning from use: the model learns from corrected real certificates (essential fields: 70% → 92%; in 0.8.0,
  main laboratory 85% → 100%)
- [x] Interface: open, see the check marks, correct and relearn on screen
- [x] "Maximum Error" and "Acceptance criterion" columns, registry × certificate comparison and Error ± U matching
  the calibration system (0.7.0)
- [x] Reference standard validity: check that each standard used was valid on the calibration date (0.8.0)
- [x] Calculation check and protractor: a number only counts if the calculation closes; degrees and minutes read and
  shown as on the certificate (0.9.0)
- [x] Log of each analysis: who, when, what was read and corrected, with a Recycle bin; a correction only teaches
  once recorded (0.10.0)
- [x] Final approval by the person in charge, with a digital stamp and the check marks on the PDF (0.11.0)
- [x] PDFs with more than one page: read only the pages needed (0.12.0)
- [x] Output to the calibration system: the points go into the calibration automatically (0.13.0)
- [x] Digital signature of the approved PDF: tamper seal (0.14.0)
- [x] In operation in the calibration system: "Fill in the points with AI" button in New calibration (system 1.4.0)
- [ ] Stage 5: Test with real certificates (only the accuracy figures appear here)
- [ ] Drift prediction: predict when each instrument will go out of tolerance and suggest the calibration interval

---

<p align="center">
  <b>Machine learning study project applied to metrology: learn, measure accuracy and show the progress, with 100%
  fictitious data.</b>
</p>

<p align="center">
  🌐 <a href="README.md">Ler esta página em português</a>
</p>

<p align="center">
  <img width="100%" src="docs/img/lc_rodape.svg" alt=""/>
</p>
