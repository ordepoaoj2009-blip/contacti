# ConectaTI – Central de Chamados

Aplicação web didática para cadastro e acompanhamento de chamados técnicos.

## Tecnologias e requisitos
- Node.js 22 ou superior
- npm
- Express 4
- HTML, CSS e JavaScript no frontend
- Persistência em arquivo JSON no caminho definido por `DATA_FILE`

## Executar localmente
1. Instale o Node.js 22 ou superior.
2. No terminal, entre na pasta do projeto.
3. Execute `npm install`.
4. Execute `npm start`.
5. Acesse `http://localhost:3000`.

O servidor usa a variável `PORT` (padrão 3000). O endpoint `/api/health` retorna `{"status":"ok"}` quando o servidor está ativo.

## Publicar no Render
1. Envie todos os arquivos deste projeto para um repositório GitHub.
2. No Render, crie um novo serviço do tipo **Web Service** e conecte o repositório.
3. Configure **Runtime: Node**, **Build Command: `npm install`** e **Start Command: `npm start`**.
4. Configure Node.js 22 ou superior, conforme o campo de versão disponível na plataforma.
5. Para preservar os chamados, configure um disco persistente e defina `DATA_FILE` para um caminho dentro do ponto de montagem do disco (por exemplo, `/var/data/chamados.json`, se o disco estiver montado em `/var/data`).
6. Publique e teste a URL pública e a rota `/api/health`.

## Persistência e limitações
O sistema grava os registros em um arquivo JSON. Os dados permanecem após reinícios somente se o arquivo estiver em armazenamento persistente. Em armazenamento efêmero, os dados podem ser perdidos em reinícios ou novos deploys. Confirme o comportamento no plano e na configuração escolhidos para a hospedagem.

**Atenção:** aplicação didática sem autenticação; use apenas dados fictícios. Não é adequada para receber informações reais ou sensíveis em produção.
