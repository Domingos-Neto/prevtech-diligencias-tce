# PrevTech - Gestão de Diligências do TCE (cliente PWA)

Site estático autocontido (sem CDN e sem dependências): `index.html`,
`manifest.webmanifest`, `sw.js` e ícones. Fala com o servidor de licenças
em `https://prevtech-license-server.onrender.com` (rotas
`/v1/diligencias/*`).

Versão **compartilhada por instituto**: o código `DILI-XXXX-XXXX-XXXX` é
do instituto cliente e serve para o primeiro acesso — cria o instituto e
o usuário administrador. Depois, toda a equipe entra com e-mail e senha,
de qualquer aparelho, e todos veem as mesmas diligências.

Funcionalidades: dashboard (totais, gráfico, próximos prazos, mensagens
não lidas), diligências com servidor/matrícula/processo/protocolo TCE/
responsável/status/data de início/prazo em dias úteis (data fatal
calculada pulando fins de semana)/descrição/anexos, filtros (busca,
responsável, status, data, só mensagens novas), destaque de atrasada e
prazo crítico (≤ 3 dias), detalhe com edição, exclusão para inativos,
anexos (até 5 MB), comentários com notificação, histórico, gestão de
usuários pelo administrador e exportação para Excel (CSV pt-BR).

## Como o instituto usa

1. Abrir o endereço do sistema e, no primeiro acesso, informar o código
   **DILI-** recebido na compra.
2. Criar o instituto e o usuário administrador (nome, e-mail e senha).
3. Em **Usuários**, o administrador cadastra a equipe (nome, e-mail,
   senha e tipo). Cada pessoa entra com seu e-mail e senha — não precisa
   do código de novo.
4. Cadastrar as diligências em **Diligências → Nova diligência**,
   acompanhar prazos no **Dashboard** e comentar/anexar no detalhe.
5. Se a licença vencer ou for bloqueada, o acesso fecha até a renovação.

## Como publicar no GitHub Pages (quando aprovado)

1. Publicar primeiro a atualização do servidor de licenças (módulo
   Diligências) e conferir ao vivo.
2. Criar um repositório **público** novo (sugestão:
   `prevtech-diligencias-tce`), sem README inicial, e liberar o acesso
   do Muse a ele (Only select repositories, mantendo os demais
   marcados).
3. Subir estes arquivos na branch `main`: `index.html`,
   `manifest.webmanifest`, `sw.js`, `icon.svg` e este README.
4. No repositório: **Settings → Pages → Build and deployment →
   Deploy from a branch → `main` / `(root)` → Save**.
5. Em 1–2 minutos o sistema fica em
   `https://domingos-neto.github.io/prevtech-diligencias-tce/`.
6. Gerar uma licença DILI de teste no `/admin`, fazer o teste fictício
   ponta a ponta (primeiro acesso, usuário da equipe, diligência,
   comentário, anexo) e revogar o código de teste depois.

Nenhum dado do instituto fica neste repositório: usuários, diligências,
comentários e anexos ficam só no servidor (banco privado), nunca na
página. Não há código de demonstração nesta versão.

## Como testar localmente (antes de publicar)

1. Na pasta `license-server`, rodar o servidor local:
   `npm install` (uma vez) e `npm run dev` (sobe em
   `http://localhost:3333`, com banco em memória se não houver
   `DATABASE_URL`).
2. Gerar uma licença DILI de teste no painel local
   `http://localhost:3333/admin` (token de desenvolvimento impresso na
   inicialização, se nenhum segredo estiver configurado).
3. Servir esta pasta, por exemplo:
   `python3 -m http.server 8000` dentro de
   `prevtech-diligencias-tce-pwa/`.
4. Abrir `http://localhost:8000/?api=http://localhost:3333` — o
   parâmetro `?api=` aponta o PWA para o servidor local e fica salvo no
   aparelho. Sem esse parâmetro, o PWA usa o servidor oficial.
5. Usar só dados fictícios no teste.
