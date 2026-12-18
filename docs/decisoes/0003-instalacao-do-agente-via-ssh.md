# 0003 — Instalação do agente pelo painel via SSH, ou por comando

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Com a coleta por agente ([0002](0002-agente-com-conexao-de-saida.md)), cada servidor novo precisa receber o agente. A ideia original do projeto era conectar aos servidores por SSH com chave; ela passa a servir para a instalação. Instalar exige root, porque cria um usuário e um serviço do systemd. Por isso a chave usada aqui é sensível.

## Decisão

Há dois caminhos, e os dois terminam no mesmo estado (agente instalado com um token próprio):

**1. Pelo painel, via SSH** (só admin)

- O admin informa endereço, porta e usuário, e escolhe a chave:
  - **gerada pela mãe** (par Ed25519, a mãe mostra a chave pública para pôr no `authorized_keys`), que é a opção recomendada;
  - ou uma chave privada colada no painel.
- O usuário SSH precisa de `sudo`. Se o `sudo` pedir senha, ela é pedida na hora e **nunca é guardada**.
- **Identidade do servidor:** na primeira conexão, o painel mostra a impressão digital da chave do host para o admin confirmar. Depois ela fica fixada, e uma chave diferente bloqueia a conexão.
- **Guarda da chave privada:** criptografada com AES-256-GCM por uma chave mestra que vem da variável de ambiente `MONISERVER_SECRET_KEY`, nunca do banco. Um dump do banco sozinho não expõe as chaves. A API nunca devolve a chave privada.
- **Depois de instalar**, a opção "apagar a chave desta máquina" vem marcada por padrão, porque o SSH não é mais necessário para monitorar. Quem quiser guardar para reinstalar ou atualizar desmarca.
- Biblioteca: `ssh2` no Node.

**2. Por comando, sem SSH pela mãe**

- O painel gera um comando com um token de cadastro de uso único, válido por 1 hora:
  `curl -fsSL https://<mãe>/install.sh | sudo bash -s -- --token <token>`
- O mesmo script pode ser baixado e lido antes de rodar.

## Consequências

- Cadastrar um servidor fica em "informar o IP e clicar", sem perder a opção manual para quem não quer dar SSH com sudo à mãe.
- A `MONISERVER_SECRET_KEY` vira item obrigatório de backup: sem ela, as chaves guardadas não podem ser lidas.
- A mãe precisa alcançar o servidor por SSH só no momento da instalação.
