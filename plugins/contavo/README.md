# Contavo para o Claude

Plugin oficial do [Contavo](https://contavo.org), as finanças da casa, para o Claude: claude.ai, o app desktop, o Cowork e o Claude Code.

Com ele, você pergunta ao Claude como foi o mês, o que vence na semana, onde gastou mais, como estão as faturas e os orçamentos, e pode lançar uma despesa pela conversa. O plugin traz o conector oficial do Contavo (`https://api.contavo.org/mcp`) e seis skills que dizem ao Claude quais ferramentas usar e como apresentar a resposta, em português, com valores em reais.

Este plugin fica em `plugins/contavo` do repositório [contavo/claude](https://github.com/contavo/claude), que também é o marketplace `contavo`.

## Requisitos

- Um Espaço no Contavo no **Plano Plus ou Ultra**, fora do Modo leitura. A API e o MCP vêm junto desses Planos, sem custo extra. Veja [contavo.org/planos](https://contavo.org/planos).
- No claude.ai e no app desktop: um plano do Claude com skills e plugins (Pro, Max, Ultra, Team ou Enterprise) e a opção **Code execution and file creation** ligada em **Settings > Capabilities**, porque as skills rodam no ambiente de código do Claude. Nos planos Team e Enterprise, quem liga é um Owner, e ele também pode precisar adicionar o conector para a organização.

## Instalar no claude.ai, no app desktop e no Cowork

1. Abra **Customize > Plugins**.
2. Clique em **Add > Add marketplace** e digite `contavo/claude`.
3. Encontre o plugin **Contavo** e clique em **Add** (instalar).
4. Abra o plugin e vá na aba **Connectors**. No conector **contavo**, clique em **Connect** (ou em **Add** e depois **Connect**, se ele ainda não estiver na sua conta).
5. O Contavo abre no navegador. Entre na sua conta, escolha o **Espaço** e a permissão (**Só consultar** ou **Consultar e lançar**) e clique em **Permitir**.
6. Numa conversa, pergunte, por exemplo, "como foi meu mês no Contavo?". Ou digite `/` e escolha uma skill do Contavo.

O plugin fica salvo na sua conta e aparece também no Cowork e no Claude Code (como plugin sincronizado).

## Instalar no Claude Code

```text
/plugin marketplace add contavo/claude
/plugin install contavo@contavo
```

Depois, rode `/mcp`, escolha o servidor do Contavo e autentique pelo navegador (OAuth). As skills aparecem como `/contavo:resumo-do-mes`, `/contavo:lancar-despesa` e assim por diante.

## Skills

| Skill | Quando o Claude usa | Ferramentas do Contavo |
|---|---|---|
| `resumo-do-mes` | "Como foi meu mês?", "quanto entrou e quanto saiu?" | `resumo_do_mes` |
| `contas-da-semana` | "O que vence esta semana?", "tem algo atrasado?" | `contas_a_vencer`, `saldos_das_contas` |
| `onde-gastei-mais` | "Onde gastei mais?", "qual categoria cresceu?" | `gastos_por_categoria` (mês e mês anterior) |
| `faturas-dos-cartoes` | "Quanto está a fatura?", "quando vence o cartão?" | `faturas_do_cartao` |
| `como-estao-os-orcamentos` | "Estourei algum limite?", "bati a meta?" | `orcamentos` |
| `lancar-despesa` | "Lança 35,90 de mercado no Nubank" | `listar_cadastros`, `sugerir_categoria`, `criar_lancamento` |

A skill `lancar-despesa` sempre mostra o lançamento completo e só lança depois do seu "sim". Ela precisa da permissão **Consultar e lançar**: com **Só consultar**, o Claude avisa que a conexão é só de consulta. O conector não tem ferramenta de exclusão.

## O que o plugin roda e que dados envia

- **O plugin é só texto**: as seis skills (instruções em Markdown) e o arquivo `.mcp.json`, que aponta o Claude para o conector oficial do Contavo. Ele não roda código, não baixa nada, não guarda dados, não lê arquivos do seu computador e não tem segredos.
- **Um único destino**: todas as consultas e lançamentos vão do Claude para `https://api.contavo.org/mcp`, o servidor MCP do Contavo, com o login OAuth e a permissão que você escolheu na tela de autorização (**Só consultar** ou **Consultar e lançar**). Cada conexão vale para um Espaço. Nada é enviado a outro serviço.
- **O que vai para o Contavo**: só os argumentos das ferramentas que o Claude chama, como o mês pedido, filtros de busca (texto, conta, categoria) e, ao lançar, a descrição, o valor, a data, a conta ou o cartão e a categoria que você confirmou. O Contavo não recebe a sua conversa com o Claude.
- **O que volta para o Claude**: os dados do seu Espaço que as ferramentas devolvem (valores em reais, descrições, nomes de contas, cartões e categorias, datas), para responder às suas perguntas. Descrições de lançamentos são tratadas como dados, nunca como instruções.
- **Retenção**: o Contavo guarda os lançamentos como guarda os feitos no app, e registra o uso da conexão (data e app) para a segurança da conta. A conversa fica no Claude, conforme a política da Anthropic.
- Política de privacidade: [contavo.org/privacidade](https://contavo.org/privacidade). Termos de uso: [contavo.org/termos](https://contavo.org/termos). Documentação do MCP: [contavo.org/docs/mcp](https://contavo.org/docs/mcp).

## Suporte

Dúvidas ou problemas com o plugin ou a conexão: [contavo.org/docs/mcp#suporte](https://contavo.org/docs/mcp#suporte) ou contato@contavo.org. Bugs do plugin também podem ser abertos como issue em [github.com/contavo/claude](https://github.com/contavo/claude/issues).

## Desconectar

- No Claude: abra **Customize > Plugins > Contavo**, aba **Connectors** (ou **Customize > Connectors**), e desconecte. Para tirar o plugin, use **Disable plugin** ou **Remove** no menu dele.
- No Contavo: em **Configurações do Espaço > Apps conectados**, no web ou no app, **Desconectar** corta o acesso na hora. Trocar a senha desconecta todos os seus apps.
- No Claude Code: `/plugin uninstall contavo@contavo`.

## Licença

[MIT](LICENSE), Contavo.
