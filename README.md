# 📊 Qualis Economia 2021–2024

Dashboard interativo para exploração dos estratos Qualis dos periódicos de **Economia** avaliados pela CAPES no quadriênio 2021–2024.

🔗 **[Acesse o dashboard →](https://andrefbrandao21.github.io/qualis-economia/)**

---

## ✨ Funcionalidades

- 🔍 **Busca em tempo real** por título ou ISSN
- 🎛️ **Filtros** por estrato (A1–C) e área principal
- 📊 **Gráficos interativos** de distribuição por estrato (barras e pizza)
- 📋 **Tabela ordenável** com paginação configurável
- ⬇️ **Exportação CSV** dos dados filtrados

## 🗂️ Estratos cobertos

| Estrato | Descrição |
|---------|-----------|
| A1 – A4 | Excelência internacional |
| B1 – B4 | Alta e média qualidade |
| C       | Não pontuado |

## 🚀 Como usar localmente

Basta abrir o arquivo no navegador — sem dependências, sem build:

```bash
git clone https://github.com/andrefbrandao21/qualis-economia.git
cd qualis-economia
open index.html   # macOS
# ou xdg-open index.html no Linux
# ou só arraste o arquivo pro navegador
```

## 🛠️ Tecnologias

- HTML5 + CSS3 puro (sem frameworks)
- [Chart.js 4](https://www.chartjs.org/) para os gráficos
- Dados embutidos diretamente no HTML (zero backend)

## 📄 Fonte dos dados

Classificação oficial **Qualis Periódicos 2021–2024** da [CAPES](https://www.gov.br/capes/pt-br), área de avaliação: Economia.

---

> Desenvolvido para facilitar a consulta pública aos dados Qualis. Não possui vínculo oficial com a CAPES.
