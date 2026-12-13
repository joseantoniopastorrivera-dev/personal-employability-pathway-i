<p align="center">
  <img src="docs/assets/header.svg" alt="Employability Pathway I: IPE I, 1st year of DAM, work and careers" width="100%">
</p>

<p align="center"><b>Class work, homework and exam preparation for Personal Employability Pathway I (IPE I), 1st year of DAM.</b></p>

Course material for IPE I in the 1st year of DAM (Multiplatform Application Development) at IES Isidra de Guzmán, 2025-26, filed by term. The documents are in Spanish. The second-year module, IPE II, has its own repository: [`personal-employability-pathway-ii`](https://github.com/joseantoniopastorrivera-dev/personal-employability-pathway-ii).

```text
   TERM 1            TERM 2              TERM 3
 +----------+     +------------+     +-------------+
 | Risk     | --> | Employment | --> | Job search  |
 | (PRL)    |     | contracts  |     | and CV      |
 +----------+     +------------+     +-------------+
```

---

## Getting started

```powershell
gh repo clone joseantoniopastorrivera-dev/personal-employability-pathway-i
cd personal-employability-pathway-i
```

Open the `.odt` and `.doc` files with LibreOffice or Word, and the `.pdf` files with any PDF reader. The full course book is `1er-curso/libro-completo-itinerario-personal-para-la-empleabilidad-i.pdf`.

---

## Terms

| Folder | Content | Key idea |
| --- | --- | --- |
| `1er-curso/1a-evaluacion/` | Occupational risk prevention (PRL) assignment with its figures, class activities, homework tests and exam questions | Prevention starts by identifying the risk |
| `1er-curso/2a-evaluacion/` | Unit 2 slides on the employment relationship, a sample open-ended employment contract and Christmas homework | The contract sets the rights and duties of both parties |
| `1er-curso/3a-evaluacion/` | Sector analysis in pairs, a sample CV, a spontaneous application letter, personal branding, unit test answers and the unit 12 summary on digital competence | A job search needs a clear professional profile |

<details>
<summary><b>File layout</b></summary>

```text
1er-curso/
  libro-completo-itinerario-personal-para-la-empleabilidad-i.pdf
  1a-evaluacion/
    trabajo-1-ev-prl.doc              PRL assignment
    trabajo-primer-trimestre/         PRL assignment PDFs and figures 1-19
    preguntas-examen-primera-ev.odt   exam questions
    examen fol actualizado ....txt    exam review notes
    actividades, deberes, tests       class activities and homework
  2a-evaluacion/
    tema-2-relacion-laboral-rm.pptx   unit 2 slides
    contrato-de-trabajo-indefinido.pdf
    deberes-navidenos-ipe.odt
    IPE 1-3.jpeg                      photos of class exercises
  3a-evaluacion/
    actividad-mi-sector*.pdf/.odt     sector analysis
    curriculum-vitae-ejemplo-japr.*   sample CV
    carta-de-candidatura-espontanea.* cover letter
    marca-personal.pdf                personal branding
    ipe1-japr.odt                     unit test answers
    u12-ipe1.pdf                      unit 12 summary
```

</details>

---

## Checks

A GitHub Actions workflow runs markdownlint on every Markdown file for each pull request and each push to `main`. Run the same check locally:

```powershell
npx markdownlint-cli2 "**/*.md"
```

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator |

&copy; 2025-2026 José Antonio Pastor Rivera, IES Isidra de Guzmán (DAM).
