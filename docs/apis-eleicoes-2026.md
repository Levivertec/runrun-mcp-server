# APIs para Pesquisas Eleitorais e Apuração — Eleições 2026 (Brasil)

Levantamento de fontes de dados para (1) resultados de **pesquisas de intenção de voto**
e (2) **apuração/totalização em tempo real** das Eleições Gerais 2026.

Datas do pleito: **1º turno 04/10/2026**, **2º turno 25/10/2026**.

> **Aviso de verificação:** os endpoints abaixo **não foram testados ao vivo** — o ambiente
> onde este documento foi produzido bloqueia saída HTTPS para `tse.jus.br` (proxy responde
> 403 no CONNECT). Os padrões de URL da apuração derivam dos ciclos de 2022 e 2024 e devem
> ser confirmados contra a especificação oficial de 2026 e contra os **simulados de setembro/2026**.

---

## Parte 1 — Pesquisas eleitorais

### 1.1 A distinção que importa

O TSE publica o **registro** das pesquisas (quem contratou, quanto custou, plano amostral,
período de campo, questionário), **não os percentuais de intenção de voto em formato
estruturado**. Os números ficam no PDF do relatório anexado ao registro.

Ou seja: **se você quer a série de intenção de voto pronta para consumir, a fonte é um
agregador, não o TSE.**

### 1.2 TSE — Dados Abertos (CKAN) — *fonte oficial, metadados*

Portal roda CKAN, portanto tem API REST padrão:

```
# metadados do conjunto + lista de recursos (arquivos) com URLs de download
GET https://dadosabertos.tse.jus.br/api/3/action/package_show?id=pesquisas-eleitorais-2026

# busca de conjuntos
GET https://dadosabertos.tse.jus.br/api/3/action/package_search?q=pesquisas+eleitorais
```

- Página humana: <https://dadosabertos.tse.jus.br/dataset/pesquisas-eleitorais-2026>
- Conteúdo: pesquisas registradas, notas fiscais, questionários, bairros/municípios da amostra.
- Formato: ZIPs com CSVs (separador `;`, encoding latin-1 nos ciclos anteriores).
- Sem autenticação, sem rate limit documentado.
- Atualização: em lote, não é tempo real.

### 1.3 TSE — PesqEle (consulta pública)

- <https://pesqele-divulgacao.tse.jus.br/app/pesquisa/listar.xhtml>
- Aplicação JSF — **não há API REST pública documentada**. Consumo exige scraping de
  formulário com ViewState, o que é frágil.
- A consulta pública expõe apenas os **últimos 30 dias** de registros.
- Referência de scraping existente: <https://github.com/conre3/pesqEle>
- Filtros: eleição, UF, número de registro, empresa contratada, município, período.

### 1.4 Agregadores — *onde estão os números*

| Fonte | Acesso | Observações |
|---|---|---|
| **Eleição em Dados (E²D)** — <https://eleicaoemdados.com.br/agregador> | **API pública gratuita** | Único que anuncia API pública como produto. Média ponderada por recência e qualidade amostral, intervalos de confiança via Monte Carlo, metodologia aberta. Melhor candidato para integração direta. |
| **Poder360 — Agregador** — <https://www.poder360.com.br/iframe-ap/> | Banco aberto, extração via API do **Volt Data Lab** | Agregador mais antigo e completo do Brasil, séries desde 2000 (presidência, governos, Senado, municipais). |
| **JOTA — Agregador** | Dados disponíveis para download | Sem API formal divulgada; download de base. |
| **Base dos Dados** — <https://basedosdados.org> | SQL via **BigQuery** + pacotes Python/R/Stata | Dataset de pesquisas eleitorais tratado e padronizado. Bom para análise histórica; latência de atualização maior. |
| **ElectioLab** — <https://electiolab.com/> | Web | Cobertura presidente/governador/senado 2026. |

**Recomendação:** E²D como fonte primária de API, Poder360/Volt como segunda fonte para
validação cruzada, e o CKAN do TSE para amarrar cada pesquisa ao seu número de registro
oficial (auditabilidade).

---

## Parte 2 — Apuração em tempo real

### 2.1 A resposta curta

**`resultados.tse.jus.br` é a origem.** Não existe fonte mais rápida — as emissoras de TV,
portais e apps consomem exatamente os mesmos arquivos JSON estáticos servidos por CDN.
Qualquer API de terceiro é, por definição, esse feed + latência adicional.

- Documentação oficial 2026: <https://www.tse.jus.br/eleicoes/informacoes-tecnicas-sobre-a-divulgacao-de-resultados>
- Portal público: <https://resultados.tse.jus.br/>

### 2.2 Estrutura dos arquivos JSON

Padrão observado em 2022/2024 — **confirmar para `ele2026`**:

```
# 1) catálogo global de eleições -> descobre o código do pleito
https://resultados.tse.jus.br/oficial/comum/config/ele-c.json

# 2) configuração da eleição por UF (cargos, municípios, zonas)
https://resultados.tse.jus.br/oficial/ele2026/<COD>/config/<uf>/<uf>-p<COD>-cs.json

# 3) resultado simplificado por UF e cargo  <- o que você faz poll
https://resultados.tse.jus.br/oficial/ele2026/<COD>/dados-simplificados/<uf>/<uf>-c<CARGO>-e<COD>-r.json

# 4) resultado completo (detalhamento por município/zona)
https://resultados.tse.jus.br/oficial/ele2026/<COD>/dados/<uf>/<uf>-c<CARGO>-e<COD>-r.json

# 5) boletins de urna individuais
https://resultados.tse.jus.br/oficial/ele2026/arquivo-urna/<COD>/config/<uf>/<uf>-p<COD>-cs.json
```

- `<COD>` = código do pleito (ex.: `544`/`546` = 1º/2º turno de 2022). **Descubra pelo
  `ele-c.json`, nunca hardcode.**
- `<uf>` = sigla minúscula (`sp`, `rj`, …). `br` agrega o país; `zz` = exterior.
- `<CARGO>` = código do cargo com 4 dígitos (`0001` presidente, `0003` governador,
  `0005` senador, `0006` deputado federal, `0007` deputado estadual).
- Exemplo real de 2022: `https://resultados.tse.jus.br/oficial/ele2022/544/dados-simplificados/br/br-c0001-e000544-r.json`

### 2.3 Como minimizar o delay

O feed é **pull**, não há webhook nem push. Estratégia:

1. **Conditional GET** — envie `If-None-Match` (ETag) / `If-Modified-Since`. Respostas 304
   são baratas e permitem poll agressivo sem transferir payload.
2. **Intervalo de 5–15 s** por arquivo durante a totalização. Abaixo disso você só gera
   304s: o TSE regrava os arquivos em ciclos, não continuamente.
3. **Priorize `dados-simplificados`** para o placar ao vivo (payload pequeno) e busque
   `dados` completos com frequência menor.
4. **Respeite o `Cache-Control` da CDN** — ignorar não acelera nada, o objeto na borda é o
   mesmo.
5. **Paralelize por UF/cargo**, não por reduzir o intervalo de um mesmo arquivo.
6. Leia o campo de horário/percentual de seções totalizadas dentro do próprio JSON para
   detectar staleness em vez de confiar só no relógio local.

Latência realista fim a fim: **poucos segundos** atrás da totalização oficial. Isso é o
piso técnico para qualquer consumidor, incluindo as emissoras.

### 2.4 Credenciamento e simulados

- O TSE realizou **audiência técnica em 06/07/2026** com instituições interessadas em
  divulgar resultados (requisitos tecnológicos, operacionais e de segurança).
- **Simulados em setembro/2026** permitem validar a solução antes do pleito — é aí que o
  padrão de URL de 2026 se confirma na prática. **Participe.**
- Os JSONs são públicos, mas quem vai gerar carga alta deve se credenciar.
- Canal para dúvidas: <https://30308800.tse.jus.br/>, campo Descrição iniciando com
  `Resultados - Divulgação`.
- Base normativa: Resolução TSE nº 23.760/2026.

---

## Parte 3 — Dado complementar: candidatos

Para cruzar códigos de candidato da apuração com nome, partido, foto e prestação de contas:

```
GET https://divulgacandcontas.tse.jus.br/divulga/rest/v1/...
```

- Documentação **não oficial** (OpenAPI/Swagger): <https://github.com/augusto-herrmann/divulgacandcontas-doc>
- Atualização das candidaturas: **a cada 1 hora**.
- Coloque intervalo entre requisições — a API não é oficialmente suportada e IPs abusivos
  são bloqueados.

---

## Arquitetura sugerida

```
                 ┌─ CKAN TSE (pesquisas: registro/metadados) ──┐
pesquisas ───────┤                                              ├──> normalização ──> store
                 └─ E²D / Poder360 (intenção de voto) ─────────┘

apuração ────────  resultados.tse.jus.br (poll 5–15s, conditional GET)
                          │
                          └──> DivulgaCandContas (enriquecimento, cache 1h)
```

Pontos de atenção operacionais:

- **Descoberta antes de poll**: leia `ele-c.json` no início do dia para pegar o código do
  pleito; ele muda entre 1º e 2º turno.
- **Backoff em 5xx** — durante a apuração a CDN pode estrangular clientes agressivos.
- **Idempotência**: os arquivos podem regredir momentaneamente em cenários de reprocessamento;
  descarte payloads com percentual de seções totalizadas menor que o último visto.
- **Nada de scraping do portal HTML** de `resultados.tse.jus.br` — ele consome os mesmos
  JSONs no browser, então scraping só adiciona latência e fragilidade.

---

## Referências

- [TSE — Informações técnicas sobre a divulgação de resultados 2026](https://www.tse.jus.br/eleicoes/informacoes-tecnicas-sobre-a-divulgacao-de-resultados)
- [TSE — Simulados com veículos de imprensa (jul/2026)](https://www.tse.jus.br/comunicacao/noticias/2026/Julho/tse-fara-simulados-com-veiculos-de-imprensa-para-testar-divulgacao-dos-resultados-das-eleicoes-2026)
- [TSE — Resolução nº 23.760/2026](https://www.tse.jus.br/legislacao/compilada/res/2026/resolucao-no-23-760-de-2-de-marco-de-2026)
- [Portal de Dados Abertos do TSE](https://dadosabertos.tse.jus.br/)
- [Dataset — Pesquisas Eleitorais 2026](https://dadosabertos.tse.jus.br/dataset/pesquisas-eleitorais-2026)
- [PesqEle — consulta às pesquisas registradas](https://pesqele-divulgacao.tse.jus.br/app/pesquisa/listar.xhtml)
- [Eleição em Dados — agregador com API pública](https://eleicaoemdados.com.br/agregador)
- [Poder360 — agregador de pesquisas](https://www.poder360.com.br/pesquisas/conheca-o-agregador-de-pesquisas-eleitorais-do-poder360/)
- [Base dos Dados — pesquisas eleitorais](https://basedosdados.org/dataset/fb38dbe8-03ce-46b4-a6b7-638ade03999c)
- [Documentação não oficial da API DivulgaCandContas](https://github.com/augusto-herrmann/divulgacandcontas-doc)
- [conre3/pesqEle — scraper do PesqEle](https://github.com/conre3/pesqEle)
