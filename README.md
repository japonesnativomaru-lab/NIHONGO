# NIHONGO 日本語 — protótipo inicial

## Publicar no Netlify usando GitHub
1. Extraia este ZIP.
2. No GitHub, abra o repositório `nihongo-app`.
3. Escolha **Add file → Upload files**.
4. Envie `index.html`, `manifest.webmanifest` e `sw.js` (os três arquivos na raiz, não a pasta ZIP).
5. Confirme em **Commit changes**.
6. No Netlify, importe o repositório `nihongo-app`. Para este projeto, não é necessário comando de build; o diretório de publicação é `.`.

## Limitações desta versão
Este é um protótipo visual e funcional de navegação, com conteúdo de demonstração. Não há login real, banco de dados, pagamentos, armazenamento seguro de PDFs, controle de acesso Premium nem painel administrativo protegido. O formulário de aula grava apenas na memória da página e não deve receber dados privados. Essas funções exigem backend e regras de segurança antes de disponibilizar a alunos.
