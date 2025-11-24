# ☕ CoffeeAcademy Front

O **CoffeeAcademy Front** é uma plataforma desenvolvida em **Angular**
com o objetivo de simular e modernizar o sistema acadêmico utilizado
pelos alunos do **IFCE**.\
A proposta é oferecer uma experiência muito mais:

-   🎨 Atrativa visualmente\
-   ⚡ Rápida e intuitiva\
-   📱 Responsiva\
-   🔍 Com fluxos simplificados\
-   📚 Focada na rotina acadêmica real do aluno

Este projeto reimagina a interface e a experiência do sistema acadêmico
tradicional, trazendo navegação mais fluida e padrões modernos de UI/UX.

## 🚀 Tecnologias Utilizadas

-   **Angular 18+**
-   **TypeScript**
-   **SCSS (Sass)**
-   **RxJS**
-   **Arquitetura modular**
-   **Angular CLI**

## 🔗 Navegação do Projeto (Sem Backend)

Atualmente, o projeto ainda **não possui backend integrado**, então
todas as páginas funcionam com **dados mockados** e podem ser acessadas
diretamente via rota.

### ▶️ Rotas Públicas

  Página / Perfil                    Rota
  ---------------------------------- ---------------------------
  Splash Screen                      `/`
  Login --- Aluno                    `/aluno`
  Login --- Professor                `/professor`
  Login --- Pais de Aluno            `/pais-de-aluno`
  Login --- Egresso                  `/egresso`
  Login --- Coordenador              `/coordenador`
  Login --- Coordenador de Estágio   `/coordenador-de-estagio`
  Login --- Gestor                   `/gestor`

### ▶️ Rotas Pós-Login (mock)

  Página              Rota
  ------------------- -------------------
  Home do Aluno       `/home`
  Home do Professor   `/home-professor`
  Home do Gestor      `/home-gestor`

### ▶️ Funcionalidades Internas (mock)

  Página                     Rota
  -------------------------- -------------------------
  Vagas de Emprego           `/vagas-de-emprego`
  Calendário Acadêmico       `/calendario-academico`
  Horário                    `/horario`
  Boletim                    `/boletim`
  Meus Diários (Professor)   `/meus-diarios`
  Minhas Orientações         `/minhas-orientacoes`
  Sobre                      `/sobre`
  Cadastro de Aluno          `/cadastro-aluno`
  Editar Perfil              `/editar-perfil`
  Turmas                     `/turmas`

## 🧪 Como Testar as Rotas

1.  Execute o projeto:

    ``` bash
    ng serve
    ```

2.  Acesse no navegador:

        http://localhost:4200/aluno
        http://localhost:4200/home
        http://localhost:4200/horario
        http://localhost:4200/vagas-de-emprego
        http://localhost:4200/turmas

Como o projeto ainda não possui backend:

-   A autenticação não é real\
-   Nenhum dado é persistido\
-   Tudo é carregado via simulações (mock)

## 🔧 Desenvolvimento

### Servidor de desenvolvimento

``` bash
ng serve
```

### Gerar componentes

``` bash
ng generate component component-name
```

### Build

``` bash
ng build
```

## 👥 Autores

Projeto desenvolvido por:

-   **Igor Pereira de Lima**\
    🔗 [LinkedIn](https://www.linkedin.com/in/igor-pereira-lima/)

-   **Leticia Barbosa**\
    🔗 [LinkedIn](https://www.linkedin.com/in/leticia-pbs/)

-   **Iuri Jordan**\
    🔗 [LinkedIn](https://www.linkedin.com/in/iuri-jordan-11547618b/)

-   **John Alef**\
    🔗 [LinkedIn](https://www.linkedin.com/in/jonhalefy/)
