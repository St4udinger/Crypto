# Crypto (Java) — Projeto de Criptografia (trabalho de estudante)

Repositório com um projeto em **Java** desenvolvido **em grupo**, dividido em versões/pastas para estudar conceitos de programação e (no contexto do trabalho) uma ideia de “crypto”.

## O que tem neste repositório
O repo está separado em **três pastas principais**, cada uma sendo uma versão do projeto:

- `ProjetoCryptoComConstrutor/`  
  Versão focada em uso de **construtores**.
  
- `ProjetoCryptoEncapsulamento/`  
  Versão focada em **encapsulamento** (getters/setters, organização de classe etc.).
  
- `ProjetoCryptoJDBC/`  
  Versão que introduz uma estrutura relacionada a **JDBC** e contém também uma pasta `util/`.

Cada subprojeto possui:
- `src/` com o código-fonte
- `bin/` (arquivos gerados/compilados do ambiente/IDE)

## Estrutura do código (visão rápida)
Em `ProjetoCryptoComConstrutor/src/projetocrypto`:
- `Principal.java` (provável classe para executar/testar)
- `Usuario.java` (classe de modelo usada pelo programa)

Em `ProjetoCryptoEncapsulamento/src/projetocrypto`:
- `Principal.java`
- `Usuario.java`

Em `ProjetoCryptoJDBC/src/`:
- pastas `projetocrypto/` e `util/` (além de `module-info.java`)

## Como rodar (do jeito mais simples)
Como o repo está no formato de projeto de IDE (com `src/` e `bin/`), o jeito mais fácil é:

1. Abrir a pasta do subprojeto (ex.: `ProjetoCryptoEncapsulamento`) na IDE.
2. Encontrar e executar a classe `Principal.java` (Run).
3. Testar as entradas/saídas pelo console (se o programa usar console).

## Observações
- Projeto feito **para estudo** (acadêmico).
- Existem versões diferentes do mesmo trabalho para praticar conceitos (construtor, encapsulamento e JDBC).
- A parte de criptografia/“crypto” pode ser experimental (não indicada para uso real/produção).

## Créditos
Projeto desenvolvido **em grupo**.
