
# 🌐 Gerador de Certificados
<div align="center">
  <img src="./public/gerador-certificados-angular.png" alt="Logo do Projeto" width="600"/>
</div>

<p align="center">
  <a href="https://github.com/guedes-jr/Angular-gerador-certificado">
    <img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/guedes-jr/Angular-gerador-certificado">
  </a>
  <a href="https://github.com/guedes-jr/Angular-gerador-certificado/issues">
    <img alt="GitHub issues" src="https://img.shields.io/github/issues/guedes-jr/Angular-gerador-certificado">
  </a>
  <a href="https://github.com/guedes-jr/Angular-gerador-certificado/network">
    <img alt="GitHub forks" src="https://img.shields.io/github/forks/guedes-jr/Angular-gerador-certificado">
  </a>
  <a href="https://github.com/guedes-jr/Angular-gerador-certificado/stargazers">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/guedes-jr/Angular-gerador-certificado">
  </a>
  <a href="https://github.com/guedes-jr/Angular-gerador-certificado/blob/main/LICENSE">
    <img alt="GitHub license" src="https://img.shields.io/github/license/guedes-jr/Angular-gerador-certificado">
  </a>
</p>

## 📝 Sumário

- [🛠️ Sobre o Projeto](#sobre-o-projeto)
- [🧰 Tecnologias Utilizadas](#tecnologias-utilizadas)
- [✨ Funcionalidades](#funcionalidades)
- [📋 Requisitos](#requisitos)
- [🎨 UI e Estilização](#ui-e-estilização)
- [🚀 Instalação](#instalacao)
- [📊 Diagrama de Fluxo de Processo](#diagrama-de-fluxo-de-processo)
- [📁 Estrutura de Pastas](#estrutura-de-pastas)
- [📄 Licença](#licenca)
- [📧 Contato](#contato)

## 🛠️Sobre o Projeto

Projeto desenvolvido em curso sobre Angular 19, da Rocketseat. Consiste em um software para gerar certificados.

## 🧰 Tecnologias Utilizadas

- [Angular - 19.2.20](https://v19.angular.dev/overview)

## ✨ Funcionalidades

- CRUD de novos certificados
- Visualizar e baixar certificados emitidos

## 📋 Requisitos

- [Angular 19.2.20](https://v19.angular.dev/overview)
- [Node.js 24 ou superior](https://nodejs.org/pt/blog/release/v24.5.0)

## 🎨 UI e Estilização

O template visual completo do sistema está disponível no [Figma](https://www.figma.com/design/s8R6x53pwjgePzY8TPHc9R/Gest%C3%A3o-de-Certificados--Community-?node-id=0-1&p=f&t=34Laks64LGqiamqq-0) – com layout responsivo, paleta de cores personalizada e tipografia consistente.

### 🔤 Fonte

* **Inter**, sans-serif
* **Dancing Script**, sans-serif

## 🚀 Instalação

### Clonando o Repositório

```bash
git clone https://github.com/guedes-jr/Angular-gerador-certificado.git
```
### Instalação dos modulos

```bash
npm install
```

### Iniciar o projeto

```bash
bg server
```
O sistema ficará disonível através do link:
`- http://localhost:4200/`

### Compilar o projeto

```bash
ng build
```

## 🧭 Diagrama de Fluxo de Processo
### 📌 Diagrama Estrutural (Arquitetura de Pastas)

```mermaid
flowchart TD

    A[Angular App]

    A --> B[src]
    B --> C[main.ts]
    B --> D[index.html]
    B --> E[styles.css]

    B --> F[app]

    F --> G[App Root]
    G --> G1[app.component.ts]
    G --> G2[app.routes.ts]
    G --> G3[app.config.ts]

    F --> H[_components]
    H --> H1[base-ui]
    H --> H2[item-certificado]
    H --> H3[navbar]
    H --> H4[primary-button]
    H --> H5[secondary-button]

    F --> I[pages]
    I --> I1[certificado]
    I --> I2[certificado-form]
    I --> I3[certificados]

    A --> J[public assets]
    J --> J1[certificate]
    J --> J2[navbar]
    J --> J3[favicon / imagens]
```

### 📌 Diagrama de Relacionamento entre Componentes

```mermaid
flowchart TD

    AppComponent --> NavbarComponent
    AppComponent --> RouterOutlet

    RouterOutlet --> CertificadosPage
    RouterOutlet --> CertificadoPage
    RouterOutlet --> CertificadoFormPage

    CertificadosPage --> ItemCertificadoComponent
    CertificadoFormPage --> PrimaryButtonComponent
    CertificadoFormPage --> SecondaryButtonComponent

    CertificadoPage --> BaseUIComponent
```

### 📌 Diagrama de Rotas

```mermaid
flowchart LR

    / --> CertificadosPage
    /certificado/:id --> CertificadoPage
    /novo-certificado --> CertificadoFormPage

```

## 📁 Estrutura de Pastas

```plaintext
.
├── README.md
├── angular.json
├── LICENSE
├── package-lock.json
├── package.json
├── public
│   ├── certificate
│   │   ├── certificate_bg.png
│   │   ├── certificate_ribbon.png
│   │   └── certificate_signature.svg
│   ├── favicon.ico
│   ├── gerador-certificados-angular.png
│   └── navbar
│       └── logo.svg
├── src
│   ├── app
│   │   ├── _components
│   │   │   ├── base-ui
│   │   │   │   ├── base-ui.component.css
│   │   │   │   ├── base-ui.component.html
│   │   │   │   └── base-ui.component.ts
│   │   │   ├── item-certificado
│   │   │   │   ├── item-certificado.component.css
│   │   │   │   ├── item-certificado.component.html
│   │   │   │   └── item-certificado.component.ts
│   │   │   ├── navbar
│   │   │   │   ├── navbar.component.css
│   │   │   │   ├── navbar.component.html
│   │   │   │   └── navbar.component.ts
│   │   │   ├── primary-button
│   │   │   │   ├── primary-button.component.css
│   │   │   │   ├── primary-button.component.html
│   │   │   │   └── primary-button.component.ts
│   │   │   └── secondary-button
│   │   │       ├── secondary-button.component.css
│   │   │       ├── secondary-button.component.html
│   │   │       └── secondary-button.component.ts
│   │   ├── app.component.css
│   │   ├── app.component.html
│   │   ├── app.component.spec.ts
│   │   ├── app.component.ts
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   └── pages
│   │       ├── certificado
│   │       │   ├── certificado.component.css
│   │       │   ├── certificado.component.html
│   │       │   └── certificado.component.ts
│   │       ├── certificado-form
│   │       │   ├── certificado-form.component.css
│   │       │   ├── certificado-form.component.html
│   │       │   └── certificado-form.component.ts
│   │       └── certificados
│   │           ├── certificados.component.css
│   │           ├── certificados.component.html
│   │           └── certificados.component.ts
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── tsconfig.app.json
├── tsconfig.json
└── tsconfig.spec.json
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir uma issue ou enviar um pull request.

1. Faça um fork do projeto
2. Crie uma nova branch (`git checkout -b feature/nova-funcionalidade`)
3. Commit suas alterações (`git commit -m 'Adiciona nova funcionalidade'`)
4. Faça o push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 📧 Contato

👤 **Seu Nome**

- Github: [@guedes-jr](https://github.com/guedes-jr)
- LinkedIn: [João Guedes](https://www.linkedin.com/in/jo%C3%A3o-guedes-36a440135)
- Email: joao.guedes.developer@gmail.com
