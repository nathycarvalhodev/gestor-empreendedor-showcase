[Português](README.md) | [English](README.en.md)

<div align="center">

# 🎓 Gestor Empreendedor

### Plataforma EAD para capacitação de gestores públicos

![Print do sistema](print.png)


**Cursos em vídeo, trilhas de aprendizagem, pesquisas, suporte e certificados verificáveis, tudo em um só lugar.**

<br>

[![Testar agora](https://img.shields.io/badge/▶_TESTAR_AGORA-6d28d9?style=for-the-badge&logo=github&logoColor=white)](https://nathycarvalhodev.github.io/gestor-empreendedor/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nathália_Carvalho-2563eb?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/)

<br>

![React](https://img.shields.io/badge/React-1e3a8a?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-1d4ed8?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5b21b6?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0369a1?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4c1d95?style=flat-square&logo=postgresql&logoColor=white)
![API REST](https://img.shields.io/badge/API_REST-2563eb?style=flat-square)

<br>

| 📄 44 páginas | 👥 3 perfis de acesso | 🎥 Aulas em vídeo | 🏅 Certificado verificável |
| :---: | :---: | :---: | :---: |
| área pública, aluno, operador e admin | aluno, operador e administrador | progresso acompanhado aula a aula | conferência pública por código |

</div>

---

## 📖 Sumário

- [O que é este projeto](#-o-que-é-este-projeto)
- [Galeria de telas](#-galeria-de-telas)
- [Para quem ele foi feito](#-para-quem-ele-foi-feito)
- [O problema que ele resolve](#-o-problema-que-ele-resolve)
- [Mapa das áreas por perfil](#-mapa-das-áreas-por-perfil)
- [Funcionalidades detalhadas](#-funcionalidades-detalhadas-por-área)
- [Fluxos passo a passo](#-fluxos-passo-a-passo)
- [Resultados e impacto](#-resultados-e-impacto)
- [Stack utilizada](#-stack-utilizada)
- [Arquitetura de um jeito simples](#-arquitetura-de-um-jeito-simples)
- [Meu papel no projeto](#-meu-papel-no-projeto)
- [Como testar](#-como-testar)
- [Observações honestas](#-observações-honestas)
- [Sobre mim](#-sobre-mim)

---

## 💡 O que é este projeto

O Gestor Empreendedor é uma plataforma de ensino a distância, uma EAD completa, criada para capacitar gestores públicos. Pense nela como uma escola online inteira: tem a página pública com os cursos, a sala de aula do aluno, a secretaria que atende e organiza, e a direção que administra tudo.

Na prática, a plataforma reúne:

- 📚 **Catálogo de cursos** organizado por categorias, com página de detalhes de cada curso
- 🎥 **Aulas em vídeo** com acompanhamento do que o aluno já assistiu
- 📈 **Progresso e presença** registrados para aluno e equipe acompanharem
- 📝 **Pesquisas** de avaliação e satisfação aplicadas aos alunos
- 🏅 **Certificados digitais** com código de verificação pública
- 💬 **Suporte por tickets** com conversa, anexos e acompanhamento de status
- 🛠️ **Painel administrativo** para cursos, módulos, usuários, relatórios e configurações
- 🔎 **Auditoria** das ações administrativas, para saber quem fez o quê

Eu construí e evoluí essa plataforma como desenvolvedora fullstack, e este README é o manual dela. Aqui eu explico cada área com calma, do jeito que eu gostaria de ler se estivesse conhecendo o sistema pela primeira vez.

## 🖼️ Galeria de telas

Um passeio visual pela plataforma, na ordem em que uma pessoa costuma conhecer o sistema: primeiro a página pública, depois a visão da gestão, o curso por dentro e, por fim, a aula. Todas as telas abaixo foram capturadas da demonstração pública, com dados de exemplo criados só para mostrar o funcionamento.

### 1. Página inicial pública

![Página inicial pública do Gestor Empreendedor](home.png)

*Legenda: a porta de entrada do programa. A página inicial apresenta a proposta de capacitação para liderar o empreendedorismo nos municípios fluminenses, com atalhos para cursos e categorias e um botão direto para o painel. Logo abaixo, os cartões resumem a promessa da plataforma: conteúdo de qualidade, participação ativa, acompanhamento e comunidade.*

### 2. Painel da administração

![Painel da administração do Gestor Empreendedor](print.png)

*Legenda: a sala da direção. O painel administrativo mostra a visão geral da plataforma em cartões, com alunos, cursos, atividades entregues e itens aguardando revisão, além de ações rápidas e da atividade recente. No menu lateral ficam cursos, usuários, tickets, certificados, pesquisas, relatórios, modelo de certificado, auditoria e painéis analíticos. Os números da imagem são da demonstração, não de uma turma real.*

### 3. Página do curso

![Página do curso na área do aluno](curso.png)

*Legenda: o curso por dentro. A página mostra a capa, a quantidade de aulas e a barra de progresso geral, para o aluno saber num olhar quanto já avançou e quanto falta. Abaixo, cada módulo lista suas aulas com selo de status, como entregue, e o botão para revisar ou continuar.*

### 4. Página da aula

![Página da aula com materiais de apoio e trilha lateral](aula.png)

*Legenda: a sala de aula em si. No centro ficam o título, a descrição, o aviso de atividade aprovada e os materiais de apoio para baixar. Na lateral, a trilha do módulo mostra as aulas em ordem, com marca de concluída nas que já foram feitas, para o aluno nunca se perder no caminho.*

## 👥 Para quem ele foi feito

| Perfil | Quem é | O que essa pessoa faz na plataforma |
| --- | --- | --- |
| 🎓 **Aluno** | Gestor público em capacitação | Assiste às aulas, acompanha o progresso, responde pesquisas, pede certificado e abre ticket de suporte |
| 🧑‍💼 **Operador** | Equipe de apoio e secretaria | Atende tickets, analisa solicitações de certificado, acompanha alunos e gera relatórios |
| 👑 **Administrador** | Gestão do programa | Cria cursos e módulos, gerencia usuários e pesquisas, vê dashboards, configura o sistema e consulta a auditoria |
| 🌐 **Visitante** | Qualquer pessoa, sem login | Conhece os cursos na área pública e verifica a autenticidade de um certificado |

Cada perfil enxerga só o que faz sentido para ele. O aluno não vê o painel administrativo, o operador não altera configurações do sistema, e o visitante não acessa área logada. Isso é garantido por rotas protegidas por perfil: se alguém tenta entrar numa área que não é a dele, a plataforma barra e mostra a tela de acesso não autorizado.

## 🎯 O problema que ele resolve

Programas públicos de capacitação costumam crescer rápido e, junto com o crescimento, vem a bagunça: planilha para controlar presença, e-mail para enviar certificado, mensagem solta para tirar dúvida, e ninguém sabe ao certo quem concluiu o quê.

Os problemas que eu vi de perto e que a plataforma ataca são estes:

1. **Acompanhamento manual demais.** Sem sistema, saber o progresso de cada aluno vira trabalho de formiguinha em planilha.
2. **Certificado sem prova.** Um PDF solto não prova nada. Quem recebe precisa de um jeito simples de conferir se aquele certificado é verdadeiro.
3. **Suporte espalhado.** Dúvida de aluno em vários canais se perde, não tem histórico e não tem responsável.
4. **Pesquisa desconectada.** Avaliar a satisfação e o aprendizado fora da plataforma dificulta cruzar as respostas com os cursos.
5. **Gestão sem visão.** Sem relatórios e dashboards, a coordenação decide no escuro.

A resposta do Gestor Empreendedor é juntar tudo num fluxo só: o aluno estuda, o sistema registra, a equipe acompanha, o certificado sai verificável e a gestão enxerga os números.

## 🗺️ Mapa das áreas por perfil

A plataforma tem 44 páginas divididas em quatro grandes áreas. Este é o mapa completo:

### 🌐 Área pública, sem login

| Tela | Para que serve |
| --- | --- |
| Página inicial | Apresenta o programa, os cursos em destaque e convida para o cadastro |
| Cursos | Catálogo completo de cursos disponíveis |
| Categorias | Cursos agrupados por tema, para encontrar rápido o que interessa |
| Detalhes do curso | Descrição, módulos e aulas de um curso específico |
| Assistir | Página de exibição de vídeo |
| Verificar certificado | Conferência pública da autenticidade de um certificado pelo código |
| Login | Entrada de quem já tem conta |
| Cadastro | Criação de conta de novo aluno |
| Recuperação de senha | Redefinição de senha por e-mail |
| Acesso não autorizado | Aviso quando o perfil não pode entrar naquela área |
| Página não encontrada | Tela amigável para endereço que não existe |

### 🎓 Área do aluno

| Tela | Para que serve |
| --- | --- |
| Início | Resumo do aluno, com destaque para o último curso assistido e atalhos |
| Meus cursos | Cursos em que o aluno está matriculado ou pode começar |
| Detalhes do curso | Módulos e aulas do curso, com o que já foi concluído |
| Aula | Player de vídeo da aula, comentários e envio de atividade |
| Progresso | Percentual de conclusão e histórico de avanço |
| Presença | Registro de frequência nas aulas e encontros |
| Pesquisas | Pesquisas disponíveis para responder |
| Certificados | Certificados conquistados e solicitação de novos |
| Minhas atividades | Arquivos e atividades que o aluno enviou |
| Suporte | Abertura e acompanhamento de tickets de ajuda |
| Perfil | Dados pessoais editáveis do aluno |

### 🧑‍💼 Área do operador

| Tela | Para que serve |
| --- | --- |
| Início | Visão geral do trabalho do dia, com pendências em destaque |
| Tickets | Fila de atendimentos de suporte dos alunos |
| Certificados | Análise das solicitações de certificado |
| Alunos | Lista e acompanhamento dos alunos |
| Uploads dos alunos | Atividades e arquivos enviados pelos alunos |
| Relatórios | Relatórios operacionais prontos para consulta |
| Gerar relatório | Montagem de relatório sob medida, com filtros |

### 👑 Área do administrador

| Tela | Para que serve |
| --- | --- |
| Início | Visão geral da plataforma |
| Cursos | Criação e edição dos cursos |
| Módulos do curso | Organização de módulos e aulas, com arrastar e soltar para reordenar |
| Usuários | Gestão de contas e perfis de acesso |
| Pesquisas | Criação e acompanhamento das pesquisas |
| Editar pesquisa | Montagem das perguntas de uma pesquisa |
| Certificados | Solicitações de certificado aguardando análise |
| Modelo de certificado | Configuração do visual do certificado emitido |
| Tickets | Todos os atendimentos de suporte |
| Detalhes do ticket | Conversa completa de um atendimento |
| Dashboards | Gráficos e indicadores da plataforma |
| Atividades dos alunos | O que os alunos enviaram e fizeram |
| Relatório de alunos | Visão consolidada do desempenho dos alunos |
| Auditoria | Registro das ações administrativas |
| Configurações | Ajustes gerais do sistema |
| Gerar relatório | Relatórios sob medida com exportação |

## ✨ Funcionalidades detalhadas por área

### 📚 Cursos e aulas

- Catálogo com busca e categorias, com cartões de curso e carrossel de destaques na página inicial
- Curso dividido em **módulos**, e cada módulo dividido em **aulas**, como uma trilha
- Player de vídeo com registro do que foi assistido, para o aluno retomar de onde parou
- Card de "continue assistindo" no início do aluno, apontando o último curso acessado
- Materiais de apoio da aula disponíveis para baixar
- Comentários na aula, para o aluno tirar dúvida no contexto certo
- Envio de atividade pelo aluno direto na página da aula, com área própria para rever os envios
- Informações do vídeo, como duração, buscadas automaticamente pela integração de vídeos

### 📈 Progresso, presença e acompanhamento

- Percentual de conclusão calculado a partir das aulas assistidas
- Tela de progresso para o aluno enxergar o quanto falta
- Registro de presença em aulas e encontros
- Para a equipe, lista de alunos com acompanhamento individual e pasta do aluno com seu histórico
- Relatório de alunos consolidado para a coordenação

### 🏅 Certificados verificáveis

- O aluno solicita o certificado ao concluir o curso, pela tela de Certificados
- A solicitação cai na fila da equipe, na área de Certificados do operador e do administrador
- A equipe analisa e aprova, e o certificado é gerado em PDF com os dados do aluno e do curso
- Cada certificado carrega um **código de verificação**
- Qualquer pessoa pode conferir o certificado na página pública de verificação, sem precisar de login
- O administrador configura o modelo visual do certificado numa tela própria

Esse desenho resolve o problema clássico do certificado falso: o papel pode até ser copiado, mas o código só valida se o certificado existir de verdade no sistema.

### 📝 Pesquisas

- Administrador cria pesquisas e monta as perguntas num editor próprio
- Aluno responde pela tela de Pesquisas da área dele
- As respostas ficam ligadas ao aluno e ao curso, o que facilita a leitura dos resultados
- Serve para avaliação de satisfação, de aprendizado e de qualidade do programa

### 💬 Suporte por tickets

- Aluno abre ticket pela tela de Suporte, descrevendo o problema
- A conversa acontece dentro do próprio ticket, com histórico completo
- Dá para anexar arquivos nas mensagens, dos dois lados
- Cada ticket tem status visível, para o aluno saber se está aguardando, em atendimento ou resolvido
- Operador e administrador veem a fila com filtros e métricas de atendimento
- Indicadores de leitura e envio nas mensagens, como num aplicativo de conversa

### 👑 Administração

- Criação e edição de cursos, módulos e aulas, com **arrastar e soltar** para reordenar as aulas
- Gestão de usuários, com edição de dados, troca de perfil e redefinição de senha
- Dashboards com gráficos de uso da plataforma
- Relatórios com exportação em PDF e planilha
- Configurações gerais do sistema numa tela só
- **Auditoria**: registro de quem fez cada ação administrativa, importante num sistema público

### ♿ Experiência e acessibilidade

- Tema claro e escuro, com botão de troca no topo
- Tour guiado para apresentar a plataforma a quem chega pela primeira vez
- Central de notificações dentro da plataforma
- Player com recursos de acessibilidade
- Validação de CPF no cadastro, para evitar dado errado logo na entrada
- Layout responsivo, pensado para funcionar bem no celular, que é onde muita gente estuda
- Tela de erro amigável e página de não encontrado própria, sem deixar o usuário perdido

## 🔄 Fluxos passo a passo

### 1️⃣ O aluno faz o curso até o certificado

1. O aluno se cadastra na página pública de cadastro e faz login
2. Ele entra na área do aluno e escolhe um curso em Meus cursos ou pelo catálogo
3. Na página do curso, ele vê os módulos e as aulas em ordem
4. Ele abre a primeira aula, assiste ao vídeo e baixa o material de apoio, se houver
5. Se tiver dúvida, comenta na própria aula ou abre um ticket de suporte
6. Se a aula pedir atividade, ele envia o arquivo ali mesmo
7. A cada aula concluída, o progresso dele sobe na tela de Progresso
8. No caminho, ele responde às pesquisas que aparecerem na tela de Pesquisas
9. Ao concluir o curso, ele vai até Certificados e solicita o certificado
10. A equipe analisa a solicitação e, aprovando, o certificado fica disponível para baixar em PDF

### 2️⃣ Qualquer pessoa verifica um certificado

1. A pessoa recebe um certificado, por exemplo num processo seletivo
2. Ela acessa a página pública **Verificar certificado**, sem precisar de conta
3. Ela digita o código que está impresso no certificado
4. A plataforma consulta o banco de dados e responde na hora
5. Se o código existir, ela vê os dados oficiais: aluno, curso e emissão
6. Se o código não existir, a plataforma avisa que não encontrou certificado válido

### 3️⃣ O administrador cria um curso novo

1. O administrador entra na área administrativa e abre a tela de Cursos
2. Ele cria o curso com nome, descrição, categoria e capa
3. Ele abre a tela de módulos daquele curso
4. Ele cria os módulos na ordem da trilha de aprendizagem
5. Dentro de cada módulo, ele cadastra as aulas com os vídeos e materiais
6. Se precisar mudar a ordem, ele arrasta as aulas para a nova posição
7. Com tudo pronto, o curso passa a aparecer no catálogo para os alunos

### 4️⃣ O operador atende um ticket de suporte

1. O aluno abre um ticket na tela de Suporte contando o problema
2. O ticket entra na fila da tela de Tickets do operador, com status de aguardando
3. O operador filtra a fila, abre o ticket e lê o histórico da conversa
4. Ele responde dentro do próprio ticket e pode anexar um arquivo, se ajudar
5. O aluno recebe a resposta e continua a conversa no mesmo lugar
6. Quando o problema se resolve, o operador encerra o ticket
7. As métricas de atendimento são atualizadas para a coordenação acompanhar

## 🌱 Resultados e impacto

Sem inventar número bonito: eu não afirmo quantidade de alunos formados, percentual de conclusão ou economia gerada, porque esses dados são do programa e não tenho como comprovar cada um aqui. O impacto que eu posso descrever com honestidade é o que a plataforma muda na prática de quem capacita e de quem aprende.

### Capacitação de gestores públicos em plataforma própria

O programa ganha uma casa própria na internet, em vez de depender de ferramentas genéricas e arquivos espalhados. Os gestores públicos encontram os cursos organizados por categoria e por trilha, assistem às aulas em vídeo no próprio ritmo, baixam os materiais de apoio e enviam as atividades no mesmo lugar onde estudam. Para quem coordena, cursos, módulos e aulas são criados e reordenados num painel só, sem precisar de conhecimento técnico para montar uma nova turma ou atualizar um conteúdo.

### Certificado verificável gerando confiança

O certificado deixa de ser apenas um arquivo bonito e passa a carregar um código que qualquer pessoa pode conferir na página pública de verificação, sem login e sem precisar ligar para a secretaria. Isso gera confiança dos dois lados: o gestor que concluiu o curso apresenta um documento que se prova sozinho, e quem recebe esse certificado, como um órgão público ou um processo seletivo, confirma a autenticidade em segundos. A análise da equipe antes da emissão fecha o ciclo, porque o certificado só nasce depois da conferência da conclusão.

### Progresso acompanhado, sem planilha paralela

Cada aula assistida, atividade enviada e presença registrada alimenta o progresso do aluno automaticamente. O aluno enxerga quanto já fez e quanto falta, o que ajuda a manter o ritmo até o fim da trilha. A equipe acompanha alunos, atividades e solicitações pelas telas próprias, com relatórios e dashboards para enxergar a operação inteira. O suporte por tickets e as pesquisas dentro da plataforma completam esse acompanhamento, porque dúvida, avaliação e aprendizado ficam registrados no mesmo sistema, com histórico e responsável.

| Antes, no improviso | Com a plataforma |
| --- | --- |
| Presença e conclusão controladas em planilha | Progresso e presença registrados aula a aula, no próprio sistema |
| Certificado enviado como arquivo solto, sem prova | Certificado com código de verificação pública |
| Dúvida do aluno espalhada em vários canais | Suporte por tickets, com conversa, anexos e status |
| Pesquisa de avaliação fora do curso | Pesquisas ligadas ao aluno e ao curso, dentro da plataforma |
| Coordenação decidindo sem visão do todo | Dashboards, relatórios e auditoria das ações administrativas |

Resumindo com os pés no chão: o resultado da plataforma é organizar a capacitação de ponta a ponta, da matrícula ao certificado verificável, com o progresso de cada gestor acompanhado pelo aluno e pela equipe. É esse desenho, e não um número inventado para impressionar, que eu apresento como impacto do projeto.

## 🧰 Stack utilizada

| Camada | Tecnologia | Para que eu usei |
| --- | --- | --- |
| Interface | React com TypeScript | Componentes reutilizáveis e código com tipos, mais seguro de evoluir |
| Build e desenvolvimento | Vite | Servidor de desenvolvimento rápido e build otimizado |
| Estilo | Tailwind CSS | Visual consistente, responsivo e rápido de ajustar |
| Componentes | Radix UI | Diálogos, menus e formulários acessíveis prontos para estilizar |
| Navegação | React Router | Rotas públicas e protegidas por perfil de acesso |
| Dados no cliente | TanStack Query | Cache, sincronização e estados de carregamento |
| Formulários | React Hook Form com Zod | Validação clara dos campos, do cadastro à pesquisa |
| Gráficos | Recharts | Dashboards e indicadores da área administrativa |
| Arrastar e soltar | dnd-kit | Reordenação de aulas nos módulos |
| Documentos | jsPDF e planilhas | Certificado e relatórios em PDF, relatórios em planilha |
| Banco de dados | PostgreSQL | Dados de alunos, cursos, progresso, tickets e certificados |
| Acesso aos dados | API REST | Comunicação entre a interface e o banco |
| Autenticação | Login com e-mail e senha | Cadastro, entrada, recuperação de senha e perfis |
| Arquivos | Armazenamento de arquivos | Materiais de aula, atividades e anexos de ticket |
| Regras de acesso | Permissões por linha no banco | Cada perfil só enxerga o que pode ver |
| Funções serverless | Funções no servidor | Tarefas sensíveis fora do navegador, como emissão e verificação |

## 🏗️ Arquitetura de um jeito simples

Sem complicar: a plataforma é uma aplicação web que roda no navegador e conversa com um banco de dados PostgreSQL por meio de uma API REST. O navegador cuida da tela e da experiência. O servidor cuida da verdade dos dados e das regras de quem pode ver o quê.

```mermaid
flowchart TD
    A["🌐 Visitante"] --> P["Área pública<br/>cursos e verificação de certificado"]
    B["🎓 Aluno"] --> AL["Área do aluno<br/>aulas, progresso, certificados, suporte"]
    C["🧑‍💼 Operador"] --> OP["Área do operador<br/>tickets, certificados, relatórios"]
    D["👑 Administrador"] --> AD["Área administrativa<br/>cursos, usuários, dashboards, auditoria"]
    P --> API["API REST"]
    AL --> API
    OP --> API
    AD --> API
    API --> DB[("PostgreSQL<br/>alunos, cursos, progresso,<br/>tickets, certificados")]
    API --> FILES["Armazenamento de arquivos<br/>materiais, atividades, anexos"]
    API --> FN["Funções serverless<br/>emissão e verificação"]
```

Algumas decisões que eu tomei e que fazem diferença no dia a dia:

- **Rotas protegidas por perfil.** A tela certa para a pessoa certa, e bloqueio amigável para quem tenta entrar onde não deve.
- **Permissão também no banco.** Não basta esconder o botão na tela. A regra de acesso vale na origem dos dados.
- **Componentes reaproveitados.** Cartão de curso, selo de status de ticket, filtros e diálogos aparecem em várias telas a partir de um código só.
- **Estados bem cuidados.** Carregamento, erro e lista vazia têm tratamento próprio, para a tela nunca ficar muda diante do usuário.
- **Auditoria desde cedo.** Num sistema ligado a programa público, saber quem alterou o quê não é luxo, é necessidade.

## 🙋 Meu papel no projeto

Eu sou a Nathália Carvalho, engenheira de software e desenvolvedora fullstack júnior e também professora de Biologia. Trabalhei na Territorialize de agosto de 2025 a maio de 2026, onde liderei a equipe júnior de automação e IA, e foi nesse contexto que construí e evoluí o Gestor Empreendedor.

Minha atuação no projeto incluiu:

- Construção e evolução das telas das quatro áreas: pública, aluno, operador e administrador
- Modelagem do fluxo de cursos, módulos, aulas, progresso e presença
- Fluxo completo de certificados, da solicitação do aluno à verificação pública
- Suporte por tickets com conversa, anexos, filtros e métricas
- Pesquisas, do editor de perguntas à resposta do aluno
- Relatórios e dashboards para a coordenação enxergar a operação
- Organização das entregas da equipe júnior, dividindo tarefas e revisando o que entrava

Ser professora me ajudou muito aqui. Eu penso na tela como penso numa aula: a pessoa precisa entender onde está, qual é o próximo passo e como saber que concluiu. Boa parte das escolhas de experiência da plataforma nasceu dessa cabeça de educadora.

## ▶️ Como testar

A plataforma está no ar para você conhecer:

### 👉 [nathycarvalhodev.github.io/gestor-empreendedor](https://nathycarvalhodev.github.io/gestor-empreendedor/)

Um roteiro rápido de visita:

1. **Comece pela página inicial** e repare nos cursos em destaque e nas categorias
2. **Abra o catálogo de cursos** e entre nos detalhes de um curso para ver módulos e aulas
3. **Visite a página de verificação de certificado** para entender como a conferência pública funciona
4. **Explore as áreas logadas** com os dados de exemplo já carregados
5. **Passe pela tela de Certificados** e veja como funcionam as solicitações
6. **Passe pela tela de Tickets** e veja a fila de suporte, os filtros e os status
7. **Troque o tema** entre claro e escuro no botão do topo e teste no celular também

> 💡 **Sobre os dados:** a versão publicada usa **dados de exemplo**, criados só para demonstração. Nomes, cursos, solicitações de certificado e tickets que você vê ali são fictícios e servem para mostrar o funcionamento real das telas sem expor dado de ninguém.

## 📝 Observações honestas

Prefiro ser transparente sobre o que este repositório mostra e o que ele não mostra:

- **O código completo é privado.** Este repositório apresenta o projeto e a demonstração pública. Posso mostrar a arquitetura e trechos selecionados em entrevista, com calma e contexto.
- **A demonstração usa dados de exemplo.** Ela serve para navegar e entender os fluxos. Não é o ambiente real de operação do programa.
- **Nem tudo que existe em produção aparece na demonstração.** Integrações e dados reais ficam fora da versão pública, por segurança e privacidade.
- **Não vou inventar número bonito.** Não afirmo quantidade de alunos, economia gerada ou resultado que eu não possa comprovar. O que eu afirmo é o que está aqui: as telas, os fluxos e as decisões que eu tomei.
- **É um projeto vivo na minha trajetória.** Ele representa meu nível real hoje: engenheira de software e desenvolvedora fullstack júnior, com experiência prática em automação, IA e produto educacional, aprendendo e evoluindo a cada entrega.

## 👩‍💻 Sobre mim

Sou a **Nathália Carvalho de Albuquerque**, engenheira de software e desenvolvedora fullstack com foco em automação, IA e produtos de educação. Também sou professora de Biologia, formada pela UERJ, e acredito que tecnologia boa é a que a pessoa comum consegue usar sem manual. Ironicamente, este README é um manual. Mas é porque eu gosto de explicar bem as coisas.

- 💼 LinkedIn: [linkedin.com/in/nathalia-carvalho-de-albuquerque](https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/)
- 🐙 GitHub: [github.com/nathycarvalhodev](https://github.com/nathycarvalhodev)
- 📧 E-mail: nathycarvalhoflu@gmail.com

<div align="center">

---

**Gestor Empreendedor** · Plataforma EAD para gestores públicos

Feito com React, TypeScript e muito carinho por quem ensina e por quem aprende. 💙💜

</div>
