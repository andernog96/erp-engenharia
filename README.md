# ERP Engenharia

ERP web com CRM, Serviços, Orçamentos e Propostas em PDF (fonte Outfit), Financeiro e Agenda.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `erp-engenharia`) e envie todos os arquivos desta pasta para a raiz.
2. Em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1–2 minutos o app fica em `https://<seu-usuario>.github.io/erp-engenharia/`.

## Dados, login e senha
- O app usa o Firebase (projeto `erp-engenharia-19f44`): login por e-mail/senha e banco Cloud Firestore (São Paulo), plano gratuito Spark.
- No primeiro acesso clique em **Primeiro acesso? Criar conta**. A mesma senha do login criptografa os dados (AES-256) antes de irem para o servidor.
- Acesse de qualquer computador ou celular com o mesmo e-mail e senha.
- Se esquecer a senha, os dados não podem ser recuperados. Exporte backups em **Empresa → Exportar backup**.
- Regras de segurança do Firestore: arquivo `firestore.rules` (já aplicadas no console).

## Arquivos
- `index.html` — o app
- `lib/` — jsPDF e jsPDF-AutoTable (geração do PDF)
- `fonts/` — Outfit (embutida no PDF)
- `firebase-config.js` — configuração do projeto Firebase
- `lib/firebase-*-compat.js` — SDK do Firebase 10.14.1
