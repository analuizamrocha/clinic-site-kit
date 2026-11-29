# OpenSEO

O time usa o [OpenSEO](https://app.openseo.so) para pesquisa e acompanhamento de SEO. O kit funciona sem
ele. Quando o cliente tiver projeto no OpenSEO, siga este fluxo.

O OpenSEO lê o Search Console e o GA4 do cliente, compra dados de palavra-chave, SERP e Maps com créditos,
e guarda um **contexto do projeto**. O Claude Code, outros clientes MCP e o agente do próprio OpenSEO leem
esse contexto antes de trabalhar e gravam o que aprendem. Esse contexto é a memória do cliente entre
sessões, máquinas e agentes.

Prática do kit, não regra do Google.

## O que fica onde

| O quê                                                           | Onde                                               |
| --------------------------------------------------------------- | -------------------------------------------------- |
| Negócio, meta com prazo, posicionamento, preferências de escrita | Contexto do projeto no OpenSEO                    |
| Concorrentes, páginas-chave e papel de cada uma, log de pesquisa | Contexto do projeto no OpenSEO                    |
| Números do Search Console e do GA4                               | OpenSEO (propriedade conectada) ou os consoles    |
| Relatórios de auditoria, clusters, palavras-chave e SEO local    | Relatórios do OpenSEO                             |
| Fatos do consultório                                             | `site/site.config.ts` do cliente                  |
| Código, conteúdo, ownership, changelog e compliance              | Repositório do cliente                            |
| Processo genérico                                                | Este kit                                          |

O kit é público. Muitos repositórios de cliente também são. Dado do OpenSEO não entra em arquivo, commit
ou PR sem autorização do cliente: número do Search Console, decisão de negócio, identificador do Perfil da
Empresa, nota sobre concorrente. No changelog de `docs/seo-strategy.md`, registre a hipótese e onde ela
será medida. Cite o relatório do OpenSEO pelo nome em vez de colar números.

## Abrir o cliente no OpenSEO

Faça no lançamento, depois de verificar o Search Console (passo 9 da
[ordem para um cliente novo](README.md#ordem-para-um-cliente-novo)).

1. Crie o projeto com o domínio canônico (o mesmo host do `site.config.ts`) e o mercado Brasil / português.
2. Conecte o Search Console e o GA4. `list_search_console_sites` mostra o que a conta Google enxerga.
   `set_search_console_site` liga a propriedade ao projeto.
3. Rode `/openseo:seo-project-setup` com o brief em mãos:
   - **Negócio:** quem é o profissional, o que faz, onde atende, como agenda. Registre também a forma de
     pagamento, se ela muda quais buscas interessam (por exemplo, convênio que não aceita paciente novo).
   - **Meta:** um número de negócio com data, como clique no WhatsApp até o fim do trimestre. Posição
     sozinha não é meta.
   - **Posicionamento:** só credencial verificável na página Sobre.
   - **Preferências de escrita:** o piso do conselho em `docs/compliance-guidelines.md`, o tom, o que não
     se escreve, e as proteções de ownership do projeto.
   - **Concorrentes:** os que aparecem nas buscas da cidade e no Maps.
   - **Páginas-chave:** a home e as páginas de serviço como `money`, posts que alimentam um serviço como
     `spoke`, guias amplos como `hub`. Use a mesma URL dona do mapa do assunto.
4. Se o Perfil da Empresa já existe, tire a linha de base de Maps com `/openseo:local-seo`. Esse passo gasta
   créditos.

## Loop

1. **Leia o contexto primeiro** (`get_project_context`). Confira o log de pesquisa antes de comprar dado
   que alguém já comprou.
2. **Escolha o fluxo.**

   | Skill                         | Quando                                                        | Conversa com                                      |
   | ----------------------------- | ------------------------------------------------------------- | ------------------------------------------------- |
   | `openseo:seo-project-setup`   | Contexto faltando, velho ou errado                            | Brief                                             |
   | `openseo:seo-audit`           | Próximos um a três movimentos para o site                     | `clinic-seo-audit`, [Técnico](04-tecnico.md)      |
   | `openseo:keyword-research`    | Demanda de um tema, consultas nas posições 5 a 15             | [Mapa do assunto](02-mapa-do-assunto.md)          |
   | `openseo:keyword-clustering`  | Mapear consulta para página, achar canibalização             | Tabela de ownership em `docs/seo-strategy.md`     |
   | `openseo:local-seo`           | Perfil da Empresa, grid de Maps, avaliações                   | [Autoridade local](06-autoridade-local.md)        |
   | `openseo:competitor-analysis` | Estudar um concorrente nomeado                                | Sem comparação pública com outros profissionais   |
   | `openseo:seo-report`          | Medir o efeito do que foi publicado                           | [Medição](07-medicao.md)                          |
   | `openseo:ai-visibility-audit` | Ver como respostas de IA citam o profissional                 | [Visibilidade em IA](08-visibilidade-ia.md)       |

3. **Créditos.** Ler e gravar contexto e ler Search Console e GA4 não gastam crédito. Pesquisa gasta. Peça
   aprovação antes de um lote acima de 2.000 créditos. Registre toda pesquisa paga no log.
4. **Achado vira PR no repositório do cliente.** O PR segue o `AGENTS.md`, o checklist da página e o
   compliance do projeto. Texto clínico continua nascendo com `indexable: false`.
5. **Grave de volta depois do merge.** Atualize a nota da página-chave e acrescente uma linha no log: o que
   saiu, em qual PR, quando medir.
6. **Meça sem mexer.** Espere cerca de quatro semanas depois de mudar título, texto ou link antes de julgar.
   Não mexa na página nesse intervalo.

## Regras

- No contexto entra só fato que o cliente confirmou. O que for inferência fica marcado como inferência.
- Sugestão da ferramenta não passa por cima do conselho, do `indexable: false`, da página dona de cada
  busca nem da proteção de títulos que já estão no top 3.
- Agente não muda Perfil da Empresa, Search Console, GA4 nem Vercel sem aprovação explícita do cliente. O
  OpenSEO só registra o que precisa mudar.
- Várias sessões gravam no mesmo contexto. Releia antes de gravar. Gravar uma seção substitui o texto
  inteiro dela, então junte o fato novo ao que já existe.
- Cada cliente tem o próprio projeto. Não use o contexto, a meta ou o resultado de um cliente como
  referência para outro.
