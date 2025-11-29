# Plataforma de Trilhas de Estudo para Aprendizagem Online

Este repositório contém uma aplicação web simples, desenvolvida como parte do Projeto Integrador II da UFMS, voltada para apoiar estudantes de cursos EAD na **organização de seus estudos** por meio de trilhas formativas.

A aplicação foca em oferecer uma interface amigável onde o estudante possa:

- Visualizar trilhas de estudo por disciplina ou tema;
- Explorar atividades organizadas por semana/etapas;
- Acompanhar o progresso geral das trilhas;
- Consultar orientações de uso da plataforma.

> **Observação:** Esta é uma versão estática (somente front-end), construída em HTML, CSS e Bootstrap, com foco na estrutura da interface e responsividade. Não há backend nem persistência real de dados.

---

## 🎯 Objetivo do Projeto

Desenvolver uma aplicação web responsiva que sirva como protótipo de uma **plataforma de trilhas de estudo**, contribuindo para a organização da aprendizagem online de estudantes de cursos EAD.

---

## 🧑‍🎓 Público-alvo

Estudantes de cursos superiores EAD, especialmente da área de Tecnologia da Informação, que utilizam ambientes virtuais de aprendizagem e enfrentam dificuldades para:

- Organizar o tempo de estudo;
- Acompanhar todas as atividades das disciplinas;
- Visualizar o próprio progresso ao longo do semestre.

---

## 🧱 Tecnologias Utilizadas

- **HTML5** – Estrutura do conteúdo
- **CSS3** – Estilização da interface
- **[Bootstrap 5](https://getbootstrap.com/)** – Layout responsivo, grid e componentes
- **Google Fonts** (opcional) – Personalização tipográfica
- **Font Awesome** (opcional) – Ícones para botões e seções

Não foi utilizado backend, banco de dados ou frameworks JavaScript avançados nesta etapa.

🖥️ Funcionalidades da Interface
Mesmo sendo um protótipo estático, a aplicação simula algumas funcionalidades importantes:

Navbar fixa com navegação entre:

Início

Trilhas

Ajuda

Seção de destaque (hero) com o título da plataforma e chamada para ação.

Cards de trilhas de estudo, contendo:

Nome da disciplina/tema;

Breve descrição;

Indicação de progresso (ex.: “3/8 atividades concluídas” – simulado).

Seção de visão semanal, com lista de atividades por dia ou por prioridade.

Página de ajuda, explicando como o estudante pode usar a plataforma na rotina de estudos.

📱 Responsividade
A responsividade foi implementada com Bootstrap 5, utilizando:

Sistema de grid (container, row, col-\*);

Classes utilitárias para espaçamento, alinhamento e tipografia;

Componentes como cards, navbar responsiva e buttons.

A interface se adapta para:

Celulares;

Tablets;

Desktops.

📝 Decisões de Projeto
Foi escolhida uma aplicação web estática para focar em:

Estrutura semântica com HTML;

Boas práticas de layout com CSS e Bootstrap;

Responsividade e experiência do usuário.

A lógica de trilhas, progresso e atividades foi simulada apenas na interface, deixando a implementação de backend e banco de dados para módulos/disciplinas futuros.

O design prioriza:

Interface limpa;

Facilidade de leitura;

Componentes comuns que o estudante reconhece rapidamente (cards, botões, navbar etc.).

📌 Próximos Passos (Trabalhos Futuros)
Implementar backend para salvar trilhas e atividades em banco de dados.

Adicionar autenticação de usuários (login/cadastro).

Permitir que o estudante crie e edite suas próprias trilhas.

Integrar com dados reais do AVA (quando tecnicamente viável).

Inserir gráficos reais de progresso e notificações dinâmicas.
