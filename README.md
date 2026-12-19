# Painel da Folha de Pagamento SIAPE

**[Português](#português) · [English](#english)**

---

## Português

Painel em um único arquivo HTML para analisar os relatórios de folha de pagamento do **SIAPE**:

- **L.A54120**: servidores ativos
- **L.A54127**: beneficiários de pensão

### Por que existe
Os órgãos federais recebem os relatórios brutos da folha do SIAPE, mas raramente têm ferramentas simples para analisá-los. Este painel resolve isso sem instalação e sem servidor.

### Privacidade
- Roda **100% no navegador**: nenhum dado sai do seu computador.
- Não carrega scripts externos.
- CPF e dados bancários podem ser exibidos mascarados.

### Como usar
1. Baixe o arquivo `index.html`.
2. Abra no navegador (Chrome, Edge ou Firefox).
3. Envie o arquivo exportado do SIAPE (ZIP ou relatório).
4. Consulte, filtre e exporte em PDF ou Excel.

### Licença
MIT. Veja o arquivo `LICENSE`.

---

## English

Single-file HTML dashboard for analyzing Brazil's federal payroll system (**SIAPE**) reports:

- **L.A54120**: active staff
- **L.A54127**: pension beneficiaries

### Why
Brazilian federal agencies receive raw SIAPE payroll exports but rarely have simple tools to analyze them. This dashboard fills that gap with no installation and no server.

### Privacy
- Runs **entirely in the browser**: no data leaves your machine.
- No external scripts are loaded.
- Tax IDs (CPF) and bank details can be masked.

### How to use
1. Download `index.html`.
2. Open it in a browser (Chrome, Edge or Firefox).
3. Upload the SIAPE export (ZIP or report file).
4. Browse, filter and export to PDF or Excel.

### License
MIT. See `LICENSE`.

---

## Third-party libraries / Bibliotecas de terceiros

Bundled inside `index.html`, under their own licenses:

- [PDF.js](https://github.com/mozilla/pdf.js): Apache License 2.0
- [jsPDF](https://github.com/parallax/jsPDF): MIT License
- [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable): MIT License

---

Desenvolvido por Marcio Mussa · casadopcanapolis@gmail.com
