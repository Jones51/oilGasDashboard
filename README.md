# Dashboard de Óleo e Gás

## 🛠️ Introdução
Projeto de análise de uma base de dados de poços de óleo e gás: revisão e tratamento dos dados (ETL) com Power Query e DAX, análise exploratória em Python e um dashboard interativo em Power BI.

## 📝 Problema de Negócio
Uma base histórica com grande volume de registros dificulta análises gerenciais rápidas sobre a situação do negócio. A proposta é automatizar o tratamento dos dados e reunir em um dashboard as informações que apoiam a tomada de decisão.

## 🧱 Arquitetura
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/arquitetura-dark.png">
  <img alt="Arquitetura: planilha de poços tratada em Python, modelo no Power BI com Power Query e DAX, dashboard e testes DAX com notificação pelo Power Automate." src="img/arquitetura.png" width="100%">
</picture>

## 🎓 Metodologia
1. Carregamento do arquivo base.
2. Tratamento dos dados em Python e Power Query e conexões no Power BI.
3. Desenvolvimento dos visuais do dashboard.
4. Melhorias do visual e da navegabilidade.
5. Criação de testes unitários para garantir a qualidade dos dados.
6. Criação de uma automação no Power Automate para rodar os testes e notificar o usuário.

## 📊 Habilidades
- **Power BI:** DAX, Power Query, medidas, colunas calculadas, ETL, modelagem e visualização de dados.
- **Python:** Jupyter Notebook, Pandas, análise exploratória, ETL e gráficos.
- **Power Automate:** testes unitários com DAX e automação.

## 💡 Insights
- A base é histórica e não contém dados atualizados (últimos 5 anos), o que pode decorrer de problemas na extração ou de falta de atualização.

## 🏅 Confiabilidade dos Dados
Um script DAX de validação (`unit_testing.dax`) e uma automação no Power Automate verificam diariamente se os dados estão corretos e notificam os desenvolvedores.

<img width="302" height="535" alt="image" src="https://github.com/user-attachments/assets/01e0aece-ba77-49f7-a733-ee2977b712ec" />
<img width="845" height="377" alt="image" src="https://github.com/user-attachments/assets/b57feaef-421c-4c14-880a-1dcf959784e6" />

## ▶️ Como abrir
1. Baixe o arquivo `dashboard_oleo_gas.pbix` e abra no Power BI Desktop.
2. Se o Power BI pedir, aponte a fonte de dados para a planilha `Tabela-de-pocos-limpa.xlsx`.
3. Os testes estão em `unit_testing.dax`.

## 🪄 Projeto Final

<img width="1296" height="724" alt="image" src="https://github.com/user-attachments/assets/bf5b6a4e-f2da-4e3a-9755-27a4c913834a" />

<img width="1303" height="721" alt="image" src="https://github.com/user-attachments/assets/bcc612d1-47ec-472b-8de2-fd616cda99f2" />

<img width="1286" height="719" alt="image" src="https://github.com/user-attachments/assets/71aa24bb-a86f-4dfa-ae4e-a6aae5c21bd6" />

## 🗺️ Próximos passos
- Publicar uma versão navegável ou um GIF do dashboard.
- Documentar a origem da base e o significado das medidas.
- Atualizar a base histórica.
