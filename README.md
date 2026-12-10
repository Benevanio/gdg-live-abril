# gdg-live-abril

Aplicação MuleSoft criada ao vivo no GDG Americana (live de abril de 2026) para demonstrar, de forma prática, como construir uma API com a Anypoint Platform: fluxo HTTP, transformação de dados com DataWeave e tratamento global de erros.

![MuleSoft](https://img.shields.io/badge/MuleSoft-00A0DF?style=for-the-badge&logo=mulesoft&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![DataWeave](https://img.shields.io/badge/DataWeave_2.0-00A0DF?style=for-the-badge)
![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

> Projeto didático, feito durante uma live do GDG Americana. A API trabalha com dados mockados (não há banco de dados nem integração externa nesta etapa) e tem foco na clareza do fluxo, não na complexidade. O README original prevê evoluções futuras (integração com APIs externas e Salesforce, API-led connectivity, segurança e deploy), mas nada disso está implementado nos arquivos lidos.

## O que o projeto faz

- Expõe um endpoint HTTP (`GET /gdg`) com um HTTP Listener na porta 8081.
- Monta um payload mockado com usuários (etapa "Transform (Array Users)").
- Transforma os dados com DataWeave: renomeia campos, concatena o nome completo e aplica a regra de negócio `isAdult`.
- Registra o payload transformado no console com um Logger.
- Referencia um tratamento global de erros.

## Endpoint disponível

Após iniciar a aplicação:

```http
GET http://localhost:8081/gdg
```

Porta `8081` e caminho `/gdg` confirmados em `src/main/mule/gdg-live-mulesoft.xml`.

## Exemplo de resposta

Exemplo do README original (dados mockados):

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

## Fluxo da aplicação

```text
HTTP Listener → Transform (Mock Data) → Transform (DataWeave) → Logger → Response
```

1. **HTTP Listener** — expõe o endpoint `/gdg`.
2. **Transform (Array Users)** — define um payload mockado com usuários.
3. **Transform (Map Users)** — aplica a transformação DataWeave (renomeia campos, concatena nome, aplica `isAdult`).
4. **Logger** — exibe o payload transformado no console.
5. **Error Handler** — referência a um tratamento global de erros.

## Tecnologias

- **MuleSoft Anypoint Studio** e **Mule Runtime 4.11.0** (conforme `pom.xml` e `mule-artifact.json`)
- **DataWeave 2.0**
- **Java** — versão 17, conforme `javaSpecificationVersions` em `mule-artifact.json`
- **Maven** (plugin `mule-maven-plugin` 4.7.0)
- Conectores Mule: HTTP Connector 1.11.1 e Sockets Connector 1.2.7; módulo Spring 2.1.1 (conforme `pom.xml`)

> ⚠️ **Divergência encontrada:** o README original lista "Java 8/11" nos pré-requisitos, mas o `mule-artifact.json` do projeto exige Java 17 (`"javaSpecificationVersions": ["17"]`). Use o JDK 17.

## Pré-requisitos

- Java (JDK 17, conforme `mule-artifact.json`)
- Maven
- Anypoint Studio

## Como rodar

### 1. Clonar o repositório

```bash
git clone https://github.com/Benevanio/gdg-live-abril.git
cd gdg-live-abril
```

### 2. Importar e executar no Anypoint Studio

1. Importe o projeto no Anypoint Studio.
2. Execute a aplicação.

Depois de iniciar, teste o endpoint:

```bash
curl http://localhost:8081/gdg
```

> ⚠️ **Não confirmado nos arquivos lidos:** o README original não traz comandos Maven de build/execução (como `mvn clean install` ou `mvn package`), então eles não foram incluídos aqui — confira a documentação do Anypoint Studio antes de rodar fora da IDE.

## Estrutura

```text
gdg-live-abril/
├── src/
│   ├── main/
│   │   ├── mule/            # Fluxos Mule: gdg-live-mulesoft.xml e global.xml
│   │   └── resources/       # Recursos da aplicação
│   └── test/                # Testes
├── exchange-docs/
│   └── home.md              # Documento do Anypoint Exchange (vazio)
├── mule-artifact.json       # Metadados da aplicação Mule (runtime 4.11.0, Java 17)
├── pom.xml                  # Dependências e build Maven
└── LICENSE
```

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a sua mudança (`git checkout -b minha-mudanca`).
3. Faça commit das alterações (`git commit -m "Descreva a mudança"`).
4. Envie para o seu fork (`git push origin minha-mudanca`) e abra um Pull Request.

Sugestões bem-vindas: corrigir a versão do Java no README original, documentar os comandos Maven de build e avançar o roadmap (integração com APIs externas, segurança e deploy).

## Licença

[MIT](https://choosealicense.com/licenses/mit/) — veja o arquivo [`LICENSE`](LICENSE).

## Autor

- [Benevanio Santos](https://github.com/Benevanio) — [LinkedIn](https://www.linkedin.com/in/bene-tesla/) · [Portfólio](https://bene-teslav1.vercel.app/) · [Instagram](https://www.instagram.com/bene_tesla/)

## Referências

- [MuleSoft Anypoint Platform](https://www.mulesoft.com/platform/anypoint-platform)
- [DataWeave](https://docs.mulesoft.com/dataweave/)
- [GDG Americana](https://gdg.community.dev/gdg-americana/)
