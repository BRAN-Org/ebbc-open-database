# EBBC Open Database

<p align="left">
  <a href="https://doi.org/10.5281/zenodo.23653261"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23653261.svg" alt="Zenodo DOI"></a> <a href="#resumo-técnico"><img src="https://img.shields.io/badge/Status-Parcial-yellow" alt="Status"></a> <img src="https://img.shields.io/badge/Registros-809-blue" alt="Registros"> <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-CC_BY--NC--SA_4.0-lightgrey" alt="CC BY-NC-SA 4.0"></a>
</p>

Base de dados aberta dos anais do Encontro Brasileiro de Bibliometria e Cientometria (EBBC, 2012–2026, 3ª a 10ª edições), coletada diretamente do portal OJS oficial via OAI-PMH, com classificação de ferramentas e fontes usadas nos estudos.

---

## Resumo Técnico

| Atributo | Valor |
| :--- | :--- |
| **Fonte primária** | Portal OJS oficial do EBBC (https://ebbc.inf.br) via OAI-PMH |
| **Cobertura** | `2008–2026` — `8/9` edições com trabalhos |
| **Registros** | `809` artigos (`100.0%` com PDF/arquivo, `100.0%` com resumo) |
| **Status** | 🟡 **Parcial** (`CI: OK`, 0 duplicados, SHA-256 verificado) |
| **Completude** | Autores `100.0%` · Resumos `100.0%` · Keywords `60.0%` · PDF `100.0%` |
| **Paridade de formatos** | 100% sincronizado (JSON, CSV e SQLite + FTS5) |
| **Preservação** | Hash SHA-256 em [`provenance.json`](provenance.json) · Zenodo: [`10.5281/zenodo.23653261`](https://doi.org/10.5281/zenodo.23653261) |

---

## Cobertura por Ano / Edição

- **Edições com trabalhos catalogadas:** `8/9` (`88.9%`)  
- **Lacunas identificadas:** 1 edição ausente na fonte (2º EBBC, 2010). O 1º EBBC (2008) não teve trabalhos publicados e não conta como lacuna.

`🟢 Presente` · `🔴 Lacuna na fonte` · `⚪ Edição sem trabalhos`

```text
2008–2016 | ⚪ 1º(2008):—  🔴 2º(2010):—  🟢 3º(2012):74  🟢 4º(2014):81  🟢 5º(2016):71
2018–2026 | 🟢 6º(2018):98  🟢 7º(2020):90  🟢 8º(2022):86  🟢 9º(2024):138  🟢 10º(2026):171
```

---

## Estrutura dos Dados

Arquivos prontos para uso em `data/`:
- `data/ebbc_articles.json` — Matriz completa conforme [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json).
- `data/ebbc_articles.csv` — Tabela UTF-8 com BOM (compatível com Excel, R e pandas).
- `data/ebbc_articles.sqlite` — Banco SQLite3 com tabela `articles` e índice full-text `articles_fts`.

**Campos principais:** `id`, `doi`, `title`, `authors`, `year`, `abstract`, `keywords`, `url`, `pdf_url`, além de `event_name`, `edition`, `tools`, `identifies_tool`, `usage_stages`, `data_sources`.

---

## Uso Rápido

```python
import pandas as pd
df = pd.read_json("data/ebbc_articles.json")
print(len(df), df["year"].min(), df["year"].max())
```

```bash
sqlite3 data/ebbc_articles.sqlite "SELECT year, COUNT(*) FROM articles GROUP BY year ORDER BY year;"
```

---

## Notas e Limitações

- O `1º EBBC (2008)` não teve trabalhos publicados, por isso fica fora do total esperado de edições.
- O `2º EBBC (2010)` não está disponível no portal OJS atual da conferência; é a única lacuna da série.
- Dos 809 artigos, `584` possuem DOI original e `225` trabalhos sem DOI na origem mantêm `doi: "N/A"` com ID canônico.
- Todos os 809 registros possuem link direto para a página oficial e para o PDF.

---

## Citação e Licença

```bibtex
@misc{ebbc_open_database_2026,
  author       = {BRAN Org},
  title        = {EBBC Open Database},
  year         = {2026},
  publisher    = {BRAN Org},
  doi          = {10.5281/zenodo.23653261},
  url          = {https://doi.org/10.5281/zenodo.23653261}
}
```

**ABNT:** BRAN ORG. **EBBC Open Database**. 2026. DOI: 10.5281/zenodo.23653261. Disponível em: `<https://doi.org/10.5281/zenodo.23653261>`.

Dados sob [CC BY-NC-SA 4.0](LICENSE) (uso acadêmico e científico com atribuição); scripts em `scripts/` sob GPL-3.0.
