# Laboratório AWS — Evolução de um Site: de Servidor Único a Serverless

Projeto de aprendizado prático sobre a **evolução de arquitetura** de uma aplicação web na AWS. O laboratório acompanha três etapas: um site estático hospedado no **Amazon S3**, a migração para um site dinâmico em **Amazon EC2** com pilha **LAMP** (Linux, Apache, MySQL/MariaDB, PHP) e, por fim, a substituição do banco local por **Amazon DynamoDB** para reduzir carga operacional e ganhar escalabilidade.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, IP real, ID de conta ou dado sensível é publicado aqui.

## Objetivos

- Publicar um site estático no Amazon S3 (HTML/CSS/imagens).
- Validar um site dinâmico em EC2 com pilha LAMP lendo sabores/preços de um banco MySQL.
- Migrar a camada de dados do MySQL local para uma tabela no Amazon DynamoDB.
- Atualizar a tabela no DynamoDB e confirmar que o site reflete a mudança.
- Entender quando faz sentido evoluir de servidor único para serviços gerenciados/serverless.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Amazon S3 (site estático)** | Hospedagem de arquivos estáticos (index, CSS, imagens) em bucket |
| **Amazon EC2 + LAMP** | Site dinâmico com Apache/PHP consultando banco local |
| **Amazon DynamoDB** | Banco NoSQL gerenciado/serverless substituindo MySQL local |
| **Migração de dados/camada** | Troca da origem de dados da aplicação (MySQL → DynamoDB) |
| **Operação e escala** | Menos administração de servidor de banco; capacidade sob demanda |
| **Validação funcional** | Alterar item na tabela e verificar atualização no site |

## Cenário

Uma pequena empresa começa com um site simples para mostrar sabores de sorvete. Com o crescimento, passa a precisar atualizar o cardápio com frequência (site dinâmico). Depois de um pico de acesso, manter o banco no próprio servidor vira gargalo operacional; a evolução natural é mover a persistência para um serviço gerenciado (DynamoDB), mantendo a aplicação e reduzindo esforço de infraestrutura.

## Arquitetura

![Arquitetura da evolução do site: S3, EC2/LAMP e DynamoDB](images/arquitetura-evolution-serverless.svg)

Evolução em três fases:

1. **Estático (S3):** navegador carrega HTML/CSS/imagens direto do bucket.
2. **Dinâmico (EC2 + LAMP):** Apache/PHP renderiza a página consultando MySQL local na instância.
3. **Serverless na camada de dados (EC2 + DynamoDB):** a aplicação passa a ler/gravar na tabela DynamoDB (serviço gerenciado), removendo a dependência do banco local.

## Evidências

As capturas abaixo foram feitas durante a execução no ambiente do laboratório (sem dados sensíveis).

### Site dinâmico na pilha LAMP (antes da migração)

![Site dinâmico em EC2 com banco local](images/evidencias/01-site-dinamico-lamp.png)

### Site após migração para DynamoDB

![Site após atualização da tabela no DynamoDB](images/evidencias/02-site-apos-migracao-dynamodb.png)

## Pré-requisitos

- Conta AWS com permissões para S3, EC2 e DynamoDB (ou ambiente de laboratório).
- Bucket S3 configurado para hospedagem estática (quando aplicável ao lab).
- Instância EC2 com pilha LAMP provisionada.
- Tabela DynamoDB criada (ex.: `Products`) para receber os itens.

## Passo a passo (resumo da prática)

### 1) Site estático no S3

1. Baixar os arquivos estáticos (HTML, CSS, imagens).
2. Enviar os arquivos para o bucket S3.
3. Acessar a URL do objeto/site e confirmar a página.

### 2) Validar o site dinâmico no EC2

1. Localizar o IP público da instância EC2 (ambiente de lab).
2. Abrir no navegador via HTTP e confirmar que a lista de sabores vem do banco.

### 3) Migrar a camada de dados para DynamoDB

1. No console do DynamoDB, abrir a tabela (ex.: `Products`) e criar um item (id, sabor, preço).
2. Conectar à instância (ex.: Session Manager) e executar o script de migração fornecido pelo lab para apontar a aplicação para o DynamoDB.
3. Atualizar a página do site e confirmar que o novo item aparece.

Exemplo conceitual de item:

| Atributo | Exemplo |
|---|---|
| `id` (partition key) | `1` |
| `ProductFlavor` | `Cinnamon-spiced Chocolate` |
| `ProductPrice` | `7.99` |

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Site estático (S3) | Página carrega a partir do bucket |
| Site dinâmico (EC2/LAMP) | Página exibe sabores vindos do banco |
| Item no DynamoDB | Novo item criado na tabela |
| Após migração | Site passa a ler do DynamoDB e exibe o novo sabor |

## Boas práticas

- Preferir serviços gerenciados para reduzir operação (patching, backup, escalabilidade do banco).
- Usar IAM roles (não chaves fixas) para a aplicação acessar DynamoDB.
- Separar configuração sensível (região, tabela) por variáveis/arquivo de configuração.
- Aplicar menor privilégio (apenas as ações/tabela necessárias).
- Manter versionamento dos arquivos estáticos e do código da aplicação.
- Monitorar métricas (latência, erros, capacidade/consumo do DynamoDB).

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── arquitetura-evolution-serverless.svg
    └── evidencias/
        ├── 01-site-dinamico-lamp.png
        └── 02-site-apos-migracao-dynamodb.png
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial da AWS (Amazon S3, Amazon EC2 e Amazon DynamoDB), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 29 de outubro de 2026.
