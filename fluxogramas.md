## Fluxogramas

O GitHub renderiza os diagramas abaixo diretamente no README.

### Jornada do visitante

```mermaid
flowchart TD
    A([Visitante chega pelo Instagram<br/>@atelier_aromaessence]) --> B[Landing page<br/>index.html]
    B --> C[Cabeçalho e menu<br/>navegação por âncoras]
    B --> D[Hero<br/>Coleção Especial de Natal 2026]
    D --> E[Kits<br/>Alegria · Bons Sonhos · Bem-Estar · Serenidade]
    E --> F[Fragrâncias<br/>Cereja com Avelã · Maçã com Canela<br/>Noite de Natal · Dia a Dia Bambu]
    F --> G[Como pedir e Perguntas frequentes]
    G --> H{Como o visitante<br/>quer pedir?}
    H -->|Botão de um kit ou fragrância| I[Link wa.me com<br/>mensagem pré-preenchida]
    H -->|Botão flutuante, faixa ou menu| I
    H -->|Formulário de contato| J[JavaScript monta a mensagem<br/>nome, interesse, fragrância,<br/>quantidade e observações]
    J --> I
    I --> K(["WhatsApp (11) 97230-7467<br/>atendimento e confirmação do pedido"])

    classDef marca fill:#e9e1f5,stroke:#8f70c0,color:#16285c
    classDef pagina fill:#dbe6fb,stroke:#2a4a9b,color:#16285c
    classDef acao fill:#e4efe9,stroke:#3a7658,color:#16285c
    class A,K marca
    class B,C,D,E,F,G pagina
    class H,I,J acao
```

### Fluxo de publicação

```mermaid
flowchart LR
    A[Editar index.html<br/>no computador] --> B[git add index.html]
    B --> C[git commit -m 'mensagem']
    C --> D[git push origin main]
    D --> E[(Repositório no GitHub<br/>apduartte/aroma-essence)]
    E --> F[Hospedagem automática<br/>GitHub Pages ou Vercel]
    F --> G([Site publicado])
    G --> H[Link na bio do Instagram]

    classDef marca fill:#e9e1f5,stroke:#8f70c0,color:#16285c
    classDef pagina fill:#dbe6fb,stroke:#2a4a9b,color:#16285c
    classDef acao fill:#e4efe9,stroke:#3a7658,color:#16285c
    class A,B,C,D acao
    class E,F pagina
    class G,H marca
```
