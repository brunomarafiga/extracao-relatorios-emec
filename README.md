<div align="center">

# 🏛️ CIAI — Pipeline de Extração & Análise de Conteúdo e-MEC
### Coordenadoria de Indicadores e Avaliação Institucional • UFPR

**Mineração Automatizada de Relatórios In Loco do MEC e Análise Textual Baseada na Metodologia Bardin**

[![Python Version](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)](https://python.org)
[![UFPR](https://img.shields.io/badge/Unidade-CIAI%20%2F%20PROPLAN%20UFPR-004587)](https://www.ufpr.br)
[![Metodologia](https://img.shields.io/badge/NLP%20%26%20An%C3%A1lise-Metodologia%20Bardin-purple)](#-análise-de-conteúdo-segundo-bardin)
[![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo%20(Out%2F2025%20%E2%80%93%20Mar%2F2026)-success)](#)

</div>

---

## 📌 Visão Geral

Desenvolvido para a **Coordenadoria de Indicadores e Avaliação Institucional (CIAI)** da Universidade Federal do Paraná (UFPR), este repositório contém a suíte de scripts Python utilizada na extração, higienização, padronização e análise de dados dos **Relatórios de Avaliação In Loco** emitidos pelo Ministério da Educação (**e-MEC / SINAES**).

O pipeline transforma relatórios em PDF não estruturados em bases analíticas estruturadas (`.json` e `.csv`), viabilizando a consolidação de indicadores e a identificação de pontos de fragilidade e excelência nos cursos de graduação da universidade sob estrita conformidade com a **LGPD**.

---

## 🔄 Fluxo de Processamento de Dados

```mermaid
flowchart LR
    PDF[Relatórios e-MEC em PDF] --> Parse[extração.py: Parser e Regex]
    Parse --> Norm[1 & 2: Renomeação e Padronização]
    Norm --> Bardin[4: Análise de Conteúdo de Bardin]
    Bardin --> BI[Painel Power BI CIAI: 8 Páginas / 61 Visuais]
```

---

## 📊 Resultados & Painel Executivo (CIAI / UFPR)

As bases estruturadas por este pipeline alimentaram diretamente o painel executivo de avaliação institucional no **Microsoft Power BI**, utilizado pela Reitoria, pró-reitores e coordenadores de curso da UFPR:

* **Série Histórica Consolidada:** **4 anos (2022–2025)** de avaliações oficiais do MEC/SINAES.
* **Estrutura do Painel Power BI:** **8 páginas e 61 visuais interativos**, cobrindo *Resumo*, *Panorama Geral*, *Série Histórica*, dimensões **ODP** (Organização Didático-Pedagógica), **CDT** (Corpo Docente e Tutorial), **INFR** (Infraestrutura), *Nuvem de Palavras* e *Matriz*.
* **Governança & Privacidade:** Tratamento e anonimização de microdados sensíveis em conformidade com a LGPD antes da disponibilização analítica.

---

## 🔬 Análise de Conteúdo segundo Bardin

O script [`4_analise_bardin.py`](4_analise_bardin.py) aplica a metodologia de **Análise de Conteúdo de Laurence Bardin** sobre as justificativas textuais redigidas pelos avaliadores do MEC:
- **Pré-análise e Leitura Flutuante:** Segmentação dos blocos textuais associados a cada indicador e dimensão (ODP, CDT, INFR).
- **Exploração do Material (Codificação):** Mapeamento léxico e categorial a partir do vocabulário controlado definido em [`config.py`](config.py).
- **Tratamento dos Resultados e Inferência:** Agrupamento por categorias semânticas (Infraestrutura, Corpo Docente, Projeto Pedagógico, Acessibilidade, Gestão Acadêmica).

---

## 📂 Arquitetura dos Scripts

| Script | Função Principal |
|---|---|
| `config.py` | Centralizador de caminhos, dicionários de regex para campus/modalidade e categorias de Bardin. |
| `extração.py` | Motor de parsing via regex e OCR para extrair metadados, notas contínuas/faixa e pareceres. |
| `1_gerar_mapa_renomeacao.py` | Varre os PDFs originais e gera tabela de equivalência para padronização de arquivos. |
| `2_aplicar_renomeacao.py` | Executa a renomeação segura dos PDFs em lote conforme o código e-MEC e ano. |
| `4_analise_bardin.py` | Executa a classificação temática e gera a matriz de coocorrência de termos. |
| `test_relatorio.py` | Rotina de validação e verificação estrutural sobre os dados extraídos dos relatórios. |

---

## 🚀 Como Executar

```bash
git clone https://github.com/brunomarafiga/extracao-relatorios-emec.git
cd extracao-relatorios-emec
pip install pdfplumber pandas openpyxl
```

Para extrair e analisar:
```bash
python extração.py
python 4_analise_bardin.py
```

---

<div align="center">
Desenvolvido por <strong>Bruno Marafiga</strong><br>
Coordenadoria de Indicadores e Avaliação Institucional (CIAI) • UFPR
</div>
