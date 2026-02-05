# Consulta de Usuário GitHub em Java

Projeto simples em Java que consulta a **API do GitHub** para buscar informações
de um usuário a partir do nome informado no terminal.

## 📌 O que o projeto faz
- Solicita o nome de usuário do GitHub
- Consome a API pública do GitHub
- Retorna os dados em formato JSON
- Trata erros com try-catch
- Usa exceção personalizada para usuário não encontrado (404)

## 🛠 Tecnologias utilizadas
- Java
- HttpClient
- API REST do GitHub
- Scanner
- Tratamento de exceções
- Exceção personalizada

## ⚠ Tratamento de erro
Se o usuário não existir no GitHub, o programa lança uma exceção personalizada:

```java
if (response.status
