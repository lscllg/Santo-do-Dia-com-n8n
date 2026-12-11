# 🕊️ Santo do Dia — Automação com n8n

Todo dia às 6h da manhã, chega no meu e-mail o santo do dia com uma frase ou oração dele.
Foi meu primeiro projeto no n8n: simples, mas funciona todo dia e me ensinou o básico de automação.

## Como funciona

O workflow ([`workflow/santo-do-dia.json`](workflow/santo-do-dia.json)) tem 4 nós:

1. **Schedule Trigger**: dispara todo dia às 6h (fuso America/Sao_Paulo).
2. **Google Sheets**: lê uma planilha com um santo por dia do ano e filtra a linha cuja coluna `data` é igual à data de hoje (formato `dd/MM`).
3. **IF**: confere se veio um santo; se a data não estiver na planilha, o fluxo para sem erro e sem mandar e-mail.
4. **Gmail**: manda um e-mail em HTML com o nome do santo, a frase/oração e a data por extenso.

![Fluxo do workflow no n8n](docs/fluxo-n8n.png)

## Estrutura da planilha

| data  | santo               | frase                               |
|-------|---------------------|-------------------------------------|
| 13/11 | São Diogo de Alcalá | São Diogo de Alcalá, rogai por nós. |

## Tecnologias

n8n · Google Sheets · Gmail

## Como reproduzir

1. Crie uma conta no [n8n](https://n8n.io) (ou rode localmente).
2. Importe o arquivo `workflow/santo-do-dia.json` (menu ⋯ → *Import from file*).
3. Monte sua planilha seguindo a estrutura acima.
4. Conecte suas credenciais do Google (Sheets e Gmail) nos nós.
5. No nó do Sheets, troque `COLE_AQUI_O_ID_DA_PLANILHA` pelo ID da sua planilha. No nó do Gmail, troque `SEU_EMAIL@exemplo.com` pelo e-mail de destino.
6. Publique o workflow.

## Aprendizados

- Primeiro contato com automação por gatilho de horário
- Uso de expressões do n8n (`$now.toFormat('dd/MM')`) pra filtrar pela data
- Conectar serviços do Google via OAuth
- Cuidado com fuso horário e formato de data na planilha


## Autora

**Luísa Callegari**, estudante de Engenharia de Controle e Automação no IFSP Suzano · [LinkedIn](https://www.linkedin.com/in/lu%C3%ADsa-callegari)
