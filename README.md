# ERP Engenharia

ERP web com CRM, Serviços, Orçamentos e Propostas em PDF (fonte Outfit), Financeiro e Agenda.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `erp-engenharia`) e envie todos os arquivos desta pasta para a raiz.
2. Em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1–2 minutos o app fica em `https://<seu-usuario>.github.io/erp-engenharia/`.

## Dados e senha
- No primeiro acesso o app pede para criar uma senha. Os dados são criptografados (AES-256, chave derivada da senha) e salvos **no navegador** (localStorage).
- Fora do Claude não há sincronização entre dispositivos: use sempre o mesmo navegador e exporte backups em **Empresa → Exportar backup**.
- Se esquecer a senha, os dados não podem ser recuperados.

## Arquivos
- `index.html` — o app
- `lib/` — jsPDF e jsPDF-AutoTable (geração do PDF)
- `fonts/` — Outfit (embutida no PDF)
