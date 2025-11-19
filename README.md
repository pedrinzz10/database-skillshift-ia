# SkillShift.AI - Banco de Dados Oracle

## Sumario
1. [Visao geral e arquitetura](#1-visao-geral-e-arquitetura)  
2. [Estrutura de pastas e artefatos](#2-estrutura-de-pastas-e-artefatos)  
3. [Componentes funcionais](#3-componentes-funcionais)  
4. [Pre-requisitos](#4-pre-requisitos)  
5. [Fluxo sugerido de execucao](#5-fluxo-sugerido-de-execucao)  
6. [Dicionario de dados resumido](#6-dicionario-de-dados-resumido)  
7. [Consultas de referencia](#6-consultas-de-referencia)  
8. [Como apresentar na avaliacao](#7-como-apresentar-na-avaliacao)  
9. [Boas praticas e evolucoes sugeridas](#8-boas-praticas-e-evolucoes-sugeridas)  
10. [Regras de negocio](#9-regras-de-negocio)

## 1. Visao geral e arquitetura
SkillShift.AI e uma plataforma inteligente de requalificacao profissional projetada para apoiar trabalhadores em risco de substituicao por automacao e orientar profissionais que buscam novas habilidades alinhadas ao mercado tecnologico atual. A solucao combina:
- **Backend Java/Quarkus:** regras de negocio, seguranca, autenticacao e exposicao de uma API REST.
- **Banco Oracle:** repositorio relacional oficial com rastreabilidade das recomendacoes, empresas e usuarios.
- **IA Flask/Python:** servico de recomendacao hospedado no Render (`https://skillshift-ai-platform.onrender.com`) treinado sobre o dataset `Data_final.csv` para identificar macroareas, clusters e listas de cursos.

O fluxo completo ocorre da seguinte forma:
1. O backend Quarkus recebe a solicitacao, autentica o usuario e monta o payload com features comportamentais (op_score, raciocinio_score etc.).
2. O JSON e enviado ao endpoint `/cluster-profile` da IA Flask, que responde com cluster previsto e sugestao de cursos.
3. O backend cruza os cursos recebidos com o catalogo `t_skillshift_curso`, gera score/status, persiste em `t_skillshift_recomendacao` e retorna ao front-end.
4. Logs de integracao e payloads sao armazenados em `t_skillshift_recomendacao_ia_log`, permitindo auditoria e dashboards futuros.

Mesmo em primeira versao, o ecossistema ja esta funcional: API Java, IA publicada, integracao real e scripts Oracle prontos para execucao em laboratorio ou ambiente corporativo.

## 2. Estrutura de pastas e artefatos
| Caminho | Conteudo |
| --- | --- |
| `db/ddl/create_tables.sql` | Script DDL com as 7 tabelas `t_skillshift_*`, constraints nomeadas e colunas alinhadas ao modelo logico. |
| `db/ddl/drop_tables.sql` | Remove as tabelas na ordem correta usando `CASCADE CONSTRAINTS`. |
| `db/ddl/carga_dados_01_usuarios.sql` | Inserts dos usuarios (16 registros). |
| `db/ddl/carga_dados_02_cursos.sql` | Inserts dos cursos (116 registros, com alias tematicos variados). |
| `db/ddl/carga_dados_03_empresas.sql` | Inserts das empresas (15 registros). |
| `db/ddl/carga_dados_04_usuario_empresa.sql` | Varios vinculos N:N entre usuarios e empresas (21 registros). |
| `db/ddl/carga_dados_05_recomendacoes.sql` | Recomendacoes com cluster, payload IA e status diversificados (22 registros). |
| `db/ddl/carga_dados_06_aliases.sql` | Aliases adicionais para cursos (10 registros). |
| `db/dql/consultas.sql` | 10 consultas comentadas cobrindo SELECT simples, JOIN, GROUP BY, HAVING e analises extras. |
| `docs/img/diagrama_de_classes_java.png` | Modelo das entidades utilizadas no backend Java (referencia para CRUD em Python). |
| `docs/img/mer-skillshift.png` | Diagrama MER. |
| `docs/img/modelo_logico_gs_skillshift.png` | Modelo logico. |
| `docs/img/modelo_relacional_gs_skillshift.png` | Modelo relacional com nomenclatura `t_skillshift_*`. |

### Diagramas (visual)
![Diagrama de classes Java](docs/img/diagrama_de_classes_java.png)
![MER SkillShift](docs/img/mer-skillshift.png)
![Modelo logico SkillShift](docs/img/modelo_logico_gs_skillshift.png)
![Modelo relacional SkillShift](docs/img/modelo_relacional_gs_skillshift.png)

## 3. Componentes funcionais
### 3.1 Backend Java (Quarkus)
- Implementa autenticacao, controle de permissoes (`USER`, `GESTOR`, `ADMIN`) e integra a API REST com JDBC puro para acesso ao Oracle.
- Gerencia cadastros de usuarios, cursos e empresas, relacionamentos N:N e historico de recomendacoes.
- Orquestra chamadas para a IA Flask e garante persistencia das respostas.

### 3.2 Banco Oracle
- Guarda o catalogo oficial e registros de auditoria.
- Tabelas principais:
  - `t_skillshift_usuario`
  - `t_skillshift_curso`
  - `t_skillshift_empresa`
  - `t_skillshift_usuario_empresa`
  - `t_skillshift_recomendacao`
  - `t_skillshift_curso_alias`
  - `t_skillshift_recomendacao_ia_log`

### 3.3 Inteligencia Artificial Flask/Python
- Treinada com Random Forest e K-Means sobre `Data_final.csv`.
- Gera macroarea sugerida (Tech, Business, Human), cluster comportamental e lista de cursos recomendados.
- Exposta no Render em `https://skillshift-ai-platform.onrender.com/cluster-profile`.

### 3.4 Integracao em tempo real
1. Backend busca dados do usuario no Oracle.
2. Monta JSON com features comportamentais e envia via POST para `/cluster-profile`.
3. Recebe cluster + lista de cursos, calcula score/status e grava em `t_skillshift_recomendacao`.
4. Guarda payloads em `t_skillshift_recomendacao_ia_log` para rastreabilidade e debugging.

## 4. Pre-requisitos
- Oracle Database 19c (ou equivalente) com suporte a `GENERATED BY DEFAULT AS IDENTITY`.
- Cliente SQL (SQL*Plus, SQLcl, SQL Developer ou outro) com permissao para criar objetos no schema escolhido.
- Opcional: Oracle SQL Developer Data Modeler ou dbdiagram.io para visualizar os PNGs.

## 5. Fluxo sugerido de execucao
1. **Limpeza (opcional):**
   ```sql
   @db/ddl/drop_tables.sql
   ```
2. **Criacao das estruturas:**
   ```sql
   @db/ddl/create_tables.sql
   ```
3. **Carga de dados:** executar na ordem abaixo para manter a integridade:
   ```sql
   @db/ddl/carga_dados_01_usuarios.sql
   @db/ddl/carga_dados_02_cursos.sql
   @db/ddl/carga_dados_03_empresas.sql
   @db/ddl/carga_dados_04_usuario_empresa.sql
   @db/ddl/carga_dados_05_recomendacoes.sql
   @db/ddl/carga_dados_06_aliases.sql
   ```
4. **Validacao com consultas:**
   ```sql
   @db/dql/consultas.sql
   ```

## 6. Dicionario de dados resumido

### t_skillshift_usuario
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_usuario | NUMBER | PK, identity | Identificador. |
| nome | VARCHAR2(100) | NN | Nome completo. |
| email | VARCHAR2(120) | NN, UK | Chave natural. |
| senha_hash | VARCHAR2(255) | NN | Hash da senha. |
| idade | NUMBER(3) | NN, CK 16-80 | Idade declarada. |
| escolaridade | VARCHAR2(50) | NN | Grau academico. |
| area_atual | VARCHAR2(50) | NN | Area de atuacao atual. |
| nivel_risco | NUMBER(5,2) | DF 0, CK 0-100 | Risco de automacao. |
| tipo_perfil | VARCHAR2(20) | NN, CK ('USER','ADMIN','EMPRESA') | Papel no ecossistema. |
| criado_em | DATE | DF SYSDATE | Data de cadastro. |

### t_skillshift_curso
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_curso | NUMBER | PK, identity | Identificador. |
| nome | VARCHAR2(120) | NN | Nome do curso. |
| categoria | VARCHAR2(50) | NN | Trilha tematica (Dados, IA, etc.). |
| duracao_horas | NUMBER(4) | CK > 0 | Carga horaria. |
| plataforma | VARCHAR2(120) | - | Fonte (Alura, Coursera, etc.). |
| nivel | VARCHAR2(20) | CK ('INICIAL','INTERMEDIARIO','AVANCADO') | Nivel recomendado. |
| ativo | CHAR(1) | DF 'S', CK ('S','N') | Disponibilidade. |

### t_skillshift_empresa
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_empresa | NUMBER | PK, identity | Empresa parceira/empregadora. |
| nome | VARCHAR2(120) | NN | Nome fantasia. |
| setor | VARCHAR2(80) | - | Setor (Tecnologia, Saude...). |
| tamanho | VARCHAR2(50) | CK ('PEQUENA','MEDIA','GRANDE') | Porte. |
| cnpj | VARCHAR2(18) | UK | Documento (opcional). |

### t_skillshift_usuario_empresa
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_usuario | NUMBER | PK/FK -> usuario | Parte 1 da chave composta. |
| id_empresa | NUMBER | PK/FK -> empresa | Parte 2 da chave composta. |
| cargo | VARCHAR2(80) | - | Funcao exercida. |
| data_inicio | DATE | - | Inicio do vinculo. |

### t_skillshift_recomendacao
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_recomendacao | NUMBER | PK, identity | Identificador. |
| id_usuario | NUMBER | FK -> usuario | Destinatario. |
| id_curso | NUMBER | FK -> curso | Curso recomendado. |
| score | NUMBER(5,2) | NN, CK 0-100 | Afinidade. |
| fonte | VARCHAR2(30) | CK ('IA','EMPRESA','MANUAL') | Origem. |
| status | VARCHAR2(20) | DF 'PENDENTE', CK ('PENDENTE','EM_ANDAMENTO','CONCLUIDA') | Situacao. |
| data_recomendacao | DATE | DF SYSDATE | Data. |
| cluster_id | NUMBER | - | Cluster sugerido pela IA. |
| payload_ia | CLOB | - | Detalhes tecnicos do modelo. |

### t_skillshift_curso_alias
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_alias | NUMBER | PK, identity | Identificador. |
| id_curso | NUMBER | FK -> curso | Curso relacionado. |
| termo | VARCHAR2(150) | NN, UK (com id_curso) | Variedades/keywords usadas pela IA. |

### t_skillshift_recomendacao_ia_log
| Coluna | Tipo | Restricoes | Descricao |
| --- | --- | --- | --- |
| id_log | NUMBER | PK, identity | Evento de integracao. |
| id_usuario | NUMBER | FK -> usuario | Usuario alvo. |
| cluster_id | NUMBER | - | Cluster retornado. |
| payload_envio | CLOB | - | Request enviado para IA. |
| payload_retorno | CLOB | - | Resposta recebida. |
| status | VARCHAR2(20) | - | Resultado (OK, ERRO...). |
| erro | VARCHAR2(400) | - | Mensagem detalhada. |
| criado_em | DATE | DF SYSDATE | Momento da chamada. |

## 6. Consultas de referencia
`db/dql/consultas.sql` contem 10 consultas. As quatro primeiras satisfazem o checklist (simples, JOIN, GROUP BY e GROUP BY + HAVING). As demais ampliam a analise: distribuicao de cursos por categoria, desempenho por cluster, follow-up de pendencias, comparativo por fonte, log da IA, cobertura do catalogo, auditoria de aliases e ranking de empresas.

Exemplo (Consulta 1):
```sql
-- Consulta 1: TOP 10 usuarios com maior risco de automacao.
SELECT u.id_usuario, u.nome, u.email, u.nivel_risco
FROM t_skillshift_usuario u
ORDER BY u.nivel_risco DESC
FETCH FIRST 10 ROWS ONLY;
```

## 7. Como apresentar na avaliacao
1. Anexe as imagens de diagrama (classes, MER, modelo logico e relacional) no relatorio ou slides, referenciando este README.
2. Demonstre a aderencia ao backend Java mostrando que os campos batem com o diagrama `diagrama_de_classes_java.png`.
3. Execute `consultas.sql` para evidenciar a extracao de insights (por exemplo, risco medio por empresa ou cobranca de pendencias da IA).

## 8. Boas praticas e evolucoes sugeridas
- Criar um script `setup.sql` que invoque os demais para facilitar o deploy automatico.
- Adicionar testes de regresao com `UTPLSQL` ou scripts Python que validem integridade apos carga.
- Expandir `t_skillshift_recomendacao_ia_log` para registrar tempo de execucao e parametros do modelo, ajudando nas analises de MLOps.
- Caso novos dominios surjam (por exemplo, turmas, instrutores), seguir o mesmo padrao de nomenclatura `t_skillshift_*`.

## 9. Regras de negocio
============================================================
REGRAS DE NEGOCIO — SKILLSHIFT.AI
============================================================

### 9.1 Autenticacao e seguranca
- Usuario deve estar autenticado para acessar funcionalidades protegidas.
- Login via email + senha; sistema valida credenciais e gera token de sessao.
- Perfis:
  - `USER`: acessa apenas os proprios dados.
  - `GESTOR_EMPRESA`: acessa colaboradores da propria empresa.
  - `ADMIN`: gerencia dados globais.
- Usuarios so visualizam informacoes compatíveis com o perfil; acessos indevidos retornam HTTP 403.

### 9.2 Consentimento e uso de dados
- Geracao de recomendacoes via IA exige aceite do termo de consentimento.
- Sem consentimento, chamadas de IA sao bloqueadas.
- Dados sensiveis nao sao repassados ao modelo.
- Dataset de treinamento nao e armazenado no banco da aplicacao.

### 9.3 Geracao de recomendacoes
- Apenas usuarios autenticados solicitam recomendacoes (endpoint `/cluster-profile`).
- Backend monta JSON com features comportamentais e envia a IA.
- IA retorna cluster + lista de cursos; somente cursos existentes no banco são validos.
- Cada recomendacao registrada com `id_usuario`, `id_curso`, `score`, `fonte='IA'`, `status='PENDENTE'`, `data_recomendacao`.
- Scores abaixo de 60 nao sao exibidos.
- Falhas da IA retornam HTTP 503 com mensagem amigavel.

### 9.4 Historico e consulta
- Todo curso recomendado e persistido.
- Usuario enxergar historico proprio; gestor ve colaboradores; admin ve tudo.
- API nao gera recomendacao sem solicitacao explicita.

### 9.5 Relacao usuario x empresa (B2B)
- Usuario pode ter varios vinculos empresariais.
- Gestor acessa apenas colaboradores da empresa dele.
- Cada empresa precisa de pelo menos um gestor.
- Recomendacoes de colaboradores ficam disponiveis ao gestor.

### 9.6 Cursos e catalogo
- Cursos devem existir em `t_skillshift_curso` antes de aparecer em recomendacoes.
- Campos obrigatorios: nome, categoria, nivel, duracao, plataforma.
- IA recomenda por nome; backend faz o mapeamento para `id_curso`.
- Caso nao exista, registrar log e ignorar a recomendacao.

### 9.7 Registro e restricao de permissoes
- Apenas `ADMIN` cria/exclui empresas ou lista todos os usuarios.
- `GESTOR_EMPRESA` acessa somente usuarios da sua empresa.
- `USER` acessa apenas informacoes pessoais.
- Alteracoes em email, senha, tipo_perfil ou empresa exigem perfil `ADMIN`.

### 9.8 Integracao com a IA Flask
- IA fica acessivel via HTTPS; API nao funciona sem URL configurada.
- Resposta padrao:
  ```json
  { "cluster": X, "cursos_recomendados": ["Curso 1", "Curso 2"] }
  ```
- IA nao grava dados; apenas estima resultados.
- Backend Java persiste e aplica as regras.

### 9.9 Disponibilidade e falhas
- Se IA estiver offline: retornar HTTP 503, sem travar o backend.
- Se banco estiver indisponivel: HTTP 500 com mensagem tecnica.
- Recomendacoes antigas podem ser fallback (caso implementado).

### 9.10 Backups e integridade
- Realizar backup diario com retencao minima de 30 dias.
- Garantir restauracao em caso de corrupcao.
- Recomendacoes antigas nao podem ser sobrescritas sem registro.

============================================================
REGRA CENTRAL
============================================================
**A IA recomenda → o Java orquestra → o banco registra.**  
Cada camada tem responsabilidades claras e nao substitui as demais.
============================================================
