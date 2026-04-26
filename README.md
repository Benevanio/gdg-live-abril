# 🚀 GDG Americana — Live Abril

## Introdução ao MuleSoft + Construção de API

Este projeto foi desenvolvido como parte de uma live do GDG Americana com o objetivo de demonstrar, de forma prática, como construir uma API utilizando o **MuleSoft** e a **Anypoint Platform**.

---

## 🎯 Objetivo

Apresentar os conceitos básicos do MuleSoft através da construção de uma API simples, focando em:

* Criação de um fluxo (`flow`)
* Exposição de endpoint HTTP
* Transformação de dados com **DataWeave**
* Estrutura básica de uma aplicação Mule

---

## 🧠 Conceitos abordados

* API-led (visão inicial)
* Fluxos no Mule
* HTTP Listener
* Transform Message
* DataWeave
* Logging
* Tratamento de erros (global)

---

## ⚙️ Tecnologias utilizadas

* MuleSoft Anypoint Studio
* Mule Runtime 4.x
* DataWeave 2.0
* Java 8/11
* Maven

---

## ▶️ Como executar o projeto

### Pré-requisitos

* Java (JDK 8 ou 11)
* Maven
* Anypoint Studio

---

### Passos

1. Clone o repositório:

```bash
git clone https://github.com/Benevanio/gdg-live-abril.git
```

2. Importe o projeto no Anypoint Studio

3. Execute o projeto

---

## 🌐 Endpoint disponível

Após iniciar a aplicação:

```
GET http://localhost:8081/gdg
```

---

## 🧪 Exemplo de resposta

```json
[
  {
    "userId": 1,
    "fullName": "JOÃO DAVI",
    "isAdult": true
  },
  {
    "userId": 2,
    "fullName": "MARIA NULL",
    "isAdult": true
  }
]
```

---

## 🔄 Fluxo da aplicação

O fluxo principal segue a seguinte estrutura:

```
HTTP Listener → Transform (Mock Data) → Transform (DataWeave) → Logger → Response
```

### Etapas:

1. **HTTP Listener**

   * Expõe o endpoint `/gdg`

2. **Transform (Array Users)**

   * Define um payload mockado com usuários

3. **Transform (Map Users)**

   * Aplica transformação com DataWeave:

     * Renomeia campos
     * Concatena nome
     * Aplica regra de negócio (`isAdult`)

4. **Logger**

   * Exibe o payload transformado no console

5. **Error Handler**

   * Referência a um tratamento global de erros

---

## 📈 Próximos passos (roadmap)

Este projeto será evoluído nas próximas etapas da série:

* Integração com APIs externas
* Integração com Salesforce
* Implementação de API-led connectivity
* Segurança (OAuth / Policies)
* Deploy e boas práticas

---

## 💡 Observações

* O projeto utiliza dados mockados para fins didáticos
* Foco na clareza do fluxo, não na complexidade
* Ideal para quem está começando com MuleSoft

---

## 👨‍💻 Autor

**Benevanio Santos**
🔗 https://github.com/Benevanio

---

## 📢 Sobre a live

Este projeto faz parte de uma série de conteúdos voltados para introdução e evolução prática no ecossistema MuleSoft.

---
