# chatbot-telegram

Bot de Telegram feito no n8n que responde a temperatura atual de uma cidade do Brasil. Você manda algo como `Belo Horizonte,MG` e ele responde com a temperatura usando a API da OpenWeather.

Desafio da fase 2 da pós em IA e Automação da Rocketseat.

## O fluxo

Telegram Trigger > Formatar cidade > Buscar clima > Cidade encontrada? > Montar resposta > Enviar temperatura

Se a cidade não for encontrada, o IF manda para o nó Enviar erro.

No Formatar cidade o texto vai para a variável `queue`, já sem acento, em minúsculo e com `,br` no final. Coloquei também um limite de 60 caracteres e só aceito letras, espaço e vírgula, o resto cai no erro.

No Buscar clima mandei o parâmetro como `q` e também como `queue`. O enunciado pede `queue`, mas a OpenWeather só entende `q`, então deixei os dois com o mesmo valor. O nó está com "Never Error" ligado pra o 404 chegar no IF em vez de quebrar o fluxo.

## Arquivos

- `workflow-chatbot-telegram.json`: o workflow exportado
- `workflow-telegram-chatbot.json`: o mesmo arquivo, só com o outro nome que aparece no enunciado
- `docker-compose.yml` e `Caddyfile`: como eu rodo o n8n aqui
- `.env.example`: modelo das variáveis

Não tem token nem chave em nenhum desses arquivos.

## Variáveis

```
OPENWEATHER_API_KEY=   # chave da OpenWeather
TELEGRAM_BOT_TOKEN=    # token do BotFather
WEBHOOK_URL=           # url pública https do n8n
```

A `OPENWEATHER_API_KEY` é lida direto no nó HTTP com `{{ $env.OPENWEATHER_API_KEY }}`. Para isso funcionar o n8n precisa estar com `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` (já está no compose).

O token do Telegram vai na credencial do n8n, não no workflow.

## Rodando

Precisa de Docker. Usei o n8n 1.114.3.

1. Copie o `.env.example` para `.env` e preencha o token e a chave.
2. `docker compose up -d`
3. Pegue a url do túnel com `docker compose logs tunnel` (é a que termina em `trycloudflare.com`), coloque no `WEBHOOK_URL` do `.env` e rode `docker compose up -d n8n` de novo.
4. Abra o n8n em http://localhost:15678

Se você já tem um n8n com endereço público, pode pular o túnel e só configurar as variáveis.

## Importando o workflow

1. No n8n, crie um workflow novo, clique nos `...` no canto de cima e vá em Import from File.
2. Escolha o `workflow-chatbot-telegram.json`.
3. Abra o Telegram Trigger, em Credential clique em Create new credential e cole o token do bot.
4. Selecione essa mesma credencial nos nós Enviar temperatura e Enviar erro.
5. Salve e ative o workflow.

## Testando

Manda no bot:

- `Belo Horizonte,MG` → 🌤️ A temperatura em Belo Horizonte é de 26°C.
- `São Paulo,SP`
- `Recife,PE`
- `Xablau,ZZ` → ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).

## Coisas que me pegaram

- Clicar em Execute workflow com o workflow ativo derruba o webhook de produção do Telegram (ele só aceita um por bot). O bot fica mudo e não aparece nada em Executions. Desligar e ligar o workflow resolve.
- A url do túnel muda quando ele reinicia. Aí tem que atualizar o `WEBHOOK_URL` e reiniciar o n8n.
- Chave nova da OpenWeather demora um tempo pra ativar e até lá toda cidade dá erro.

## Sobre o túnel

Não quis deixar o painel do n8n aberto na internet. O n8n só escuta em localhost e o túnel aponta para um Caddy que só deixa passar POST em `/webhook/*`. Abrindo a url do túnel no navegador aparece só "Not found".
