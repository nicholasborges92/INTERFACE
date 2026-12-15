# Construction Quantity and Cost Interface

A local web demonstrator for organizing construction quantities, service mappings, cost records, and preliminary classification suggestions. It was used in a Brazilian road-earthwork case study connecting model-based quantity extraction, service classification, and cost references.

> This is a research demonstrator, not a validated estimating system. Every suggested service, quantity, unit, and cost must be checked by a qualified professional before use in a budget or procurement decision.

## What it demonstrates

- Search and organization of quantity records from the case study
- Consultation of mappings between model items and services
- Presentation of cost records and preliminary classification results
- A preliminary direct-cost estimate for technical review
- Translation of construction-informatics research into an inspectable local tool

The demonstrated version runs locally and does not query official cost databases in real time. Updating the data and checking compositions, units, quantities, and applicability conditions remain the user's responsibility.

## Run locally

No build step or package installation is required. From the repository root, start a local static server:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

## Repository structure

| File | Purpose |
|---|---|
| `index.html` | Interface structure |
| `styles.css` | Presentation and layout |
| `app.js` | Application logic and embedded case-study data |
| `README.md` | Documentation and limitations |

The embedded dataset makes the demonstrator self-contained, but it also makes `app.js` large. Separating data into JSON/CSV and splitting the logic into smaller modules is a planned maintainability improvement.

## Optional AI recommendation

The optional AI recommendation feature expects a backend service responding to `POST /api/recommend`. That backend is **not included** in this repository. Without it, AI recommendations are unavailable; the local interface features can still be inspected separately.

## Limitations

- Suggestions depend on the data, mappings, and criteria embedded in the application.
- The interface does not independently validate quantities, compositions, prices, measurement rules, or budgets.
- It was demonstrated in one road-earthwork case study. Use in other projects, regions, cost databases, or software versions has not been validated.
- Units, measurement criteria, execution conditions, and price compatibility must be checked before any result is used.

## Related repositories

- [GRAFO_DYNAMO](https://github.com/nicholasborges92/GRAFO_DYNAMO) — Dynamo graph used to extract quantities from a Civil 3D model
- [auditoria_nlp_sicro](https://github.com/nicholasborges92/auditoria_nlp_sicro) — audit and text-classification baseline for SICRO records mapped to ABNT NBR 15965

## License

No license has been selected yet. Public access to the code should not be interpreted as permission to reuse, modify, or redistribute it.

---

## Resumo em português

Este repositório reúne o código-fonte de uma interface local desenvolvida como demonstrador de apoio à organização de quantitativos, mapeamentos de serviços, registros de custos e sugestões preliminares de classificação. A interface foi utilizada em um estudo de caso de terraplenagem rodoviária.

A ferramenta organiza informações para análise e pode apresentar sugestões de serviços e valores preliminares. Essas sugestões precisam ser conferidas por responsável técnico antes de qualquer uso em orçamento ou contratação. A versão demonstrada é local e não consulta bases oficiais de custos em tempo real.

Para executar, inicie um servidor estático na raiz do repositório com `python -m http.server 8000` e acesse <http://localhost:8000>.

A recomendação opcional por IA depende de um backend que responda a `POST /api/recommend`; esse serviço não está incluído neste repositório.
