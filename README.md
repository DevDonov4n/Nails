# Nails by Samara 💅

<p align="center">
  <strong>Plataforma digital de agendamentos, relacionamento com clientes e gestão de um estúdio de nail design.</strong>
</p>

<p align="center">
  <a href="https://nailsbysamara.vercel.app/">Acessar aplicação</a> ·
  <a href="https://github.com/DevDonov4n/Nails">Repositório</a> ·
  <a href="https://github.com/DevDonov4n/Nails/issues">Reportar problema</a>
</p>

---

## 📖 Sobre o projeto

**Nails by Samara** é uma aplicação web criada para digitalizar a operação de um estúdio de unhas. O sistema reúne o site institucional, solicitação de agendamentos, contas de clientes, programa de fidelidade e um painel administrativo chamado **Diva**.

Além da experiência pública, o projeto possui regras de negócio executadas no servidor para proteger a agenda, calcular valores e descontos, registrar atendimentos e manter os indicadores financeiros consistentes.

### Objetivos

- Apresentar o estúdio, seus serviços e canais de contato.
- Permitir que clientes solicitem horários on-line.
- Evitar conflitos de agenda por meio de validações no backend.
- Oferecer conta com histórico de agendamentos e recompensas.
- Centralizar a gestão de agenda, despesas, resultados e campanhas.
- Manter regras comerciais e informações financeiras sob controle do servidor.

## 🌐 Aplicação

- **Produção:** [nailsbysamara.vercel.app](https://nailsbysamara.vercel.app/)
- **Código-fonte:** [DevDonov4n/Nails](https://github.com/DevDonov4n/Nails)

## ✨ Funcionalidades

### Site institucional

- Página inicial com identidade visual do estúdio.
- Apresentação dos serviços e marcas utilizadas.
- Seções institucionais, navegação e contato.
- Acesso direto ao WhatsApp.
- Layout responsivo para desktop e dispositivos móveis.
- Animações e efeitos de rolagem para enriquecer a experiência.

### Serviços e valores

O catálogo está centralizado em `src/data/services.ts`. Os valores também são definidos no backend em `src/lib/booking.ts`, que é a fonte efetiva para o cálculo do agendamento.

| Serviço | Identificador | Valor |
|---|---|---:|
| Mão | `HAND` | R$ 30,00 |
| Pé | `FOOT` | R$ 35,00 |
| Pé + mão | `BOTH` | R$ 60,00 |

- Atendimento no salão não possui taxa de deslocamento.
- Atendimento em domicílio acrescenta **R$ 5,00**.
- O backend reserva um intervalo de **2 horas** por agendamento.
- Descontos são aplicados sobre os serviços; a taxa de deslocamento não recebe desconto.

> Ao alterar o catálogo, mantenha `src/data/services.ts` e `src/lib/booking.ts` sincronizados. A duração textual apresentada no catálogo deve ser revisada junto à regra de reserva de 2 horas do backend.

### Agendamento on-line

Na rota `/agendamento`, a cliente pode:

1. Escolher um serviço.
2. Definir se o atendimento será no salão ou em domicílio.
3. Informar seus dados ou utilizar os dados da conta autenticada.
4. Informar endereço quando escolher atendimento em domicílio.
5. Selecionar uma data e consultar os horários disponíveis.
6. Enviar a solicitação para análise da administradora.

**Regras aplicadas no servidor:**

- A data precisa existir no calendário e o horário precisa estar no futuro.
- Os horários seguem o fuso `America/Sao_Paulo`.
- Expediente: segunda a sexta, das **16h às 20h**; sábados e domingos, das **9h às 18h**.
- Cada reserva ocupa duas horas.
- Solicitações pendentes e atendimentos confirmados bloqueiam o mesmo intervalo.
- A disponibilidade é verificada novamente durante a criação, evitando aceitar um horário que acabou de ser ocupado.
- Novas solicitações são registradas com status `PENDING`.

### Cadastro, login e área da cliente

- Cadastro com nome, e-mail, WhatsApp e senha.
- Login e encerramento de sessão.
- Sessão mantida por cookie HTTP-only.
- Área `/minha-conta` com histórico e situação dos agendamentos.
- Exibição dos valores, descontos, local e data do atendimento.
- Acompanhamento da evolução e das recompensas de fidelidade.

As senhas das clientes são armazenadas com hash `scrypt` e salt aleatório. Os tokens de sessão são assinados com HMAC-SHA256. A configuração de sessão utiliza `SESSION_SECRET`.

Agendamentos antigos não são associados automaticamente a uma conta apenas pelo número de WhatsApp. A reivindicação de registros históricos depende de uma verificação de titularidade que ainda não está implementada.

### Programa de fidelidade

O programa é vinculado à conta da cliente:

- A cada **5 atendimentos concluídos**, a cliente conquista uma recompensa.
- A recompensa concede **50% de desconto** sobre os serviços em um próximo agendamento elegível.
- As recompensas disponíveis são armazenadas na conta.
- Ao utilizar uma recompensa, o desconto fica registrado no agendamento e o saldo é atualizado.
- Se um agendamento que consumiu uma recompensa for cancelado, a recompensa é devolvida.
- A funcionalidade pode ser ativada ou suspensa pelo painel administrativo.

O desconto é calculado no backend e registrado no histórico do agendamento.

### Campanhas e funcionalidades

A seção **Eventos e Funcionalidades**, dentro do painel Diva, permite:

- Ativar ou suspender o programa de fidelidade.
- Ativar ou suspender descontos promocionais.
- Cadastrar campanhas promocionais com título, descrição, percentual e período.
- Editar campanhas de desconto já cadastradas.
- Pausar e reativar eventos.
- Consultar campanhas futuras, vigentes, encerradas ou pausadas.

#### Campanha de inauguração

A campanha inicial cadastrada no projeto possui as seguintes condições:

- **Desconto:** 10%.
- **Período:** 01/12/2026 a 25/12/2026.
- **Aplicação:** agendamentos criados durante o período ativo da campanha.
- **Base de cálculo:** somente o valor dos serviços.
- **Deslocamento:** não recebe desconto.

O backend calcula e persiste o desconto no momento da criação do agendamento. Alterações posteriores na campanha não reescrevem o histórico financeiro já registrado.

#### Indique e Ganhe

O recurso aparece no painel como **Em preparação**. A proposta é recompensar a cliente que indicar duas novas clientes após a conclusão dos atendimentos, mas o fluxo ainda não está disponível e não pode ser ativado nesta versão.

### Painel administrativo — Diva

A rota `/admin` oferece uma área protegida para a gestão do estúdio.

**Visão geral e financeiro**
- Indicadores de agendamentos do dia, semana e mês.
- Receita de atendimentos concluídos.
- Despesas, resultado líquido e previsão financeira.
- Comparativo mensal e gráficos.
- Meta anual configurável.
- Histórico de despesas registradas.

**Gestão de agendamentos**
- Listagem e pesquisa de solicitações.
- Filtros por status.
- Confirmação ou recusa de solicitações pendentes.
- Verificação de conflito antes da confirmação.
- Conclusão de atendimentos confirmados.
- Seleção obrigatória da forma de pagamento ao concluir: Pix, dinheiro, cartão ou outro.

**Despesas**
- Registro de valor, categoria e justificativa.
- Categorias disponíveis: material novo, reposição, urgência, manutenção e outros.
- A justificativa é obrigatória e deve conter entre 5 e 500 caracteres.

**Eventos e funcionalidades**
- Administração dos recursos disponíveis.
- Cadastro, edição, pausa e reativação de campanhas.
- Controle de período e percentual promocional.

A autenticação administrativa utiliza sessão própria, separada da sessão das clientes, com cookie `nbs_admin_session`.

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| [Next.js 16](https://nextjs.org/) | Framework web, App Router e Route Handlers |
| [React 19](https://react.dev/) | Interface e componentes |
| [TypeScript 5](https://www.typescriptlang.org/) | Tipagem estática |
| [Prisma 6](https://www.prisma.io/) | ORM e modelagem de dados |
| [Turso / libSQL](https://turso.tech/) | Banco de dados hospedado |
| [SQLite](https://www.sqlite.org/) | Banco local e provider do schema Prisma |
| [GSAP](https://gsap.com/) e [@gsap/react](https://www.npmjs.com/package/@gsap/react) | Animações e interações |
| [Anime.js](https://animejs.com/) | Animações complementares |
| [Tailwind CSS 4](https://tailwindcss.com/) | Pipeline de estilos integrado ao Turbopack |
| [ESLint 9](https://eslint.org/) | Análise estática |
| [Node.js](https://nodejs.org/) | Ambiente de execução |

As versões exatas e os scripts estão definidos em `package.json` e `package-lock.json`.

## 🏗️ Organização do projeto

A aplicação utiliza o App Router do Next.js. A estrutura principal é:

```text
Nails/
├── prisma/
│   ├── migrations/
│   ├── schema.prisma
│   ├── init-turso.sql
│   ├── loyalty-migration.sql
│   └── events-features-migration.sql
├── public/
├── scripts/
│   ├── apply-turso.cjs
│   ├── migrate-customer-accounts.cjs
│   ├── seed-admin.cjs
│   ├── seed-demo-bookings.cjs
│   └── test-prisma-turso.cjs
├── src/
│   ├── app/
│   │   ├── admin/
│   │   ├── agendamento/
│   │   ├── api/
│   │   ├── cadastro/
│   │   ├── login/
│   │   └── minha-conta/
│   ├── components/
│   │   ├── admin/
│   │   ├── animations/
│   │   └── services/
│   ├── data/
│   ├── lib/
│   └── assets/
├── .env.example
├── next.config.ts
├── package.json
└── README.md
```

### Módulos importantes

| Caminho | Responsabilidade |
|---|---|
| `src/app/page.tsx` | Página inicial |
| `src/app/agendamento/` | Fluxo de agendamento |
| `src/app/admin/` | Painel Diva |
| `src/app/minha-conta/` | Área autenticada da cliente |
| `src/app/api/` | Endpoints do sistema |
| `src/components/admin/` | Gráficos e componentes administrativos |
| `src/components/animations/` | Animações e efeitos visuais |
| `src/data/services.ts` | Catálogo de serviços exibido no site |
| `src/lib/booking.ts` | Regras de agenda, disponibilidade e preços |
| `src/lib/auth.ts` | Autenticação e sessão das clientes |
| `src/lib/prisma.ts` | Inicialização do Prisma e conexão com o banco |
| `prisma/schema.prisma` | Modelos, enums e relacionamentos |
| `scripts/` | Inicialização, migrações auxiliares e seeds |

## 🗃️ Banco de dados

O schema Prisma define os seguintes modelos:

- **User:** conta da cliente, credenciais, WhatsApp e recompensas disponíveis.
- **Booking:** dados do agendamento, serviço, local, período, status, pagamento, valores e descontos.
- **AdminUser:** credenciais administrativas e meta anual.
- **Expense:** despesas, categoria, justificativa e data.
- **PlatformFeature:** estado das funcionalidades da plataforma.
- **PlatformEvent:** campanhas, percentuais, período de validade e estado.

Os valores monetários são armazenados como inteiros em centavos. Por exemplo, R$ 30,00 é persistido como `3000`.

### Conexão

- Com `TURSO_DATABASE_URL` configurada, a aplicação conecta ao Turso por meio de `@prisma/adapter-libsql`.
- Nesse cenário, `TURSO_AUTH_TOKEN` também é obrigatório.
- Sem a URL do Turso, o Prisma utiliza o banco local definido em `DATABASE_URL`.

## 🔌 API

Principais endpoints implementados:

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/availability?date=AAAA-MM-DD` | Consulta horários disponíveis |
| POST | `/api/bookings` | Cria solicitação de agendamento |
| POST | `/api/auth/register` | Cadastro de cliente |
| POST | `/api/auth/login` | Login de cliente |
| POST | `/api/auth/logout` | Logout de cliente |
| GET | `/api/auth/me` | Consulta sessão da cliente |
| GET | `/api/customer/bookings` | Histórico e fidelidade da cliente autenticada |
| POST | `/api/customer/claim-bookings` | Endpoint de reivindicação de histórico, ainda sem vinculação automática |
| GET | `/api/platform-status` | Estado público de campanhas e funcionalidades |
| GET | `/api/admin/me` | Verifica sessão administrativa |
| POST | `/api/admin/login` | Login administrativo |
| POST | `/api/admin/logout` | Logout administrativo |
| GET | `/api/admin/bookings` | Lista agendamentos no painel |
| PATCH | `/api/admin/bookings/:id` | Atualiza status e forma de pagamento |
| GET / PATCH | `/api/admin/dashboard` | Indicadores financeiros e meta anual |
| POST | `/api/admin/expenses` | Registra uma despesa |
| GET / POST / PATCH | `/api/admin/platform-settings` | Gerencia funcionalidades e campanhas |

As rotas administrativas exigem sessão válida. Endpoints com dados de conta, agenda e painel utilizam respostas sem cache quando necessário.

## ⚙️ Configuração do ambiente

### Pré-requisitos

- Node.js compatível com Next.js 16.
- npm.
- Banco Turso e credenciais para o ambiente hospedado.
- Segredos de sessão e credenciais iniciais da administração.

### 1. Clonar e instalar

```bash
git clone https://github.com/DevDonov4n/Nails.git
cd Nails
npm install
```

### 2. Variáveis de ambiente

Crie um arquivo `.env` na raiz, tomando `.env.example` como referência:

```env
# SQLite local, utilizado pelo Prisma CLI e fallback local
DATABASE_URL="file:./dev.db"

# Turso/libSQL
TURSO_DATABASE_URL="libsql://SEU-BANCO-SUA-ORGANIZACAO.turso.io"
TURSO_AUTH_TOKEN="SEU_TOKEN_TURSO"

# Segredo para assinar sessões administrativas e de clientes
SESSION_SECRET="GERE_UM_SEGREDO_ALEATORIO_COM_PELO_MENOS_32_CARACTERES"

# Credenciais utilizadas na criação/atualização do administrador
ADMIN_EMAIL="admin@seudominio.com"
ADMIN_PASSWORD="SENHA_FORTE_COM_PELO_MENOS_12_CARACTERES"
```

Gere credenciais próprias. Nunca versione o arquivo `.env`, tokens ou senhas reais. O projeto também mantém `AUTH_SECRET` documentado no exemplo de ambiente por compatibilidade com a configuração de autenticação; confira as variáveis efetivamente utilizadas no código antes de alterar os segredos.

### 3. Preparar o banco Turso

Em um banco novo, as migrações auxiliares devem ser aplicadas na ordem adequada. Antes de executar em uma base existente, confira quais tabelas e colunas já existem e faça backup.

1. Aplicar a estrutura inicial:

   ```bash
   node scripts/apply-turso.cjs
   ```

   O script aplica `prisma/init-turso.sql`.

2. Criar a estrutura de contas e o vínculo opcional com agendamentos:

   ```bash
   npm run db:migrate:customers
   ```

3. Executar `prisma/loyalty-migration.sql` no console SQL do Turso para adicionar os campos e estruturas do programa de fidelidade.

4. Executar `prisma/events-features-migration.sql` no console SQL do Turso para criar funcionalidades, campanhas e campos de desconto promocional.

5. Gerar o Prisma Client:

   ```bash
   npm run db:generate
   ```

6. Criar ou atualizar o usuário administrador:

   ```bash
   npm run db:seed:admin
   ```

O seed utiliza `ADMIN_EMAIL` e `ADMIN_PASSWORD`. A senha administrativa deve ter pelo menos 12 caracteres.

> **Atenção:** não execute migrações repetidamente sem verificar o estado do banco. Faça backup antes de alterações e não utilize `prisma db push` em produção sem revisar o impacto.

### 4. Executar localmente

```bash
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000).

## 📜 Scripts

| Comando | Finalidade |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run start` | Inicia a aplicação compilada |
| `npm run lint` | Executa ESLint |
| `npm run db:generate` | Gera o Prisma Client |
| `npm run db:push` | Sincroniza o schema com o banco configurado no Prisma CLI; utilizar com cautela |
| `npm run db:migrate:customers` | Aplica a migração auxiliar de contas no Turso |
| `npm run db:seed:admin` | Cria ou atualiza o administrador |

Scripts auxiliares:

- `scripts/apply-turso.cjs`: aplica o SQL inicial.
- `scripts/seed-demo-bookings.cjs`: insere agendamentos de demonstração.
- `scripts/test-prisma-turso.cjs`: verifica a conexão Prisma/Turso.

## 🚀 Publicação

A aplicação está publicada na Vercel. Para preparar uma nova implantação:

1. Configure as variáveis de ambiente no projeto da Vercel.
2. Garanta que `TURSO_DATABASE_URL` e `TURSO_AUTH_TOKEN` estejam corretas.
3. Aplique migrações pendentes no banco com backup e na ordem correta.
4. Execute `npm run db:generate`.
5. Valide lint e build.
6. Teste login de cliente e administradora, disponibilidade, criação e atualização de agendamentos.
7. Confira domínio, HTTPS e cookies seguros em produção.

O deploy deve utilizar o comando `npm run build`. Não inclua segredos em variáveis públicas ou no código-fonte.

## 🔐 Segurança

- Não versione arquivos de ambiente, tokens ou senhas.
- Utilize `SESSION_SECRET` aleatório, com no mínimo 32 caracteres.
- Utilize senha administrativa forte.
- Mantenha HTTPS em produção e cookies de sessão HTTP-only.
- Proteja endpoints administrativos com autenticação no servidor.
- Não confie em preços, descontos, horários ou status enviados pelo navegador.
- Valide conflitos de agenda no backend.
- Não associe histórico de clientes sem verificar a titularidade.
- Faça backup antes de migrações e operações destrutivas.

## 🧪 Checklist de validação

- [ ] Página inicial responsiva e navegação funcionando.
- [ ] Serviços e preços apresentados corretamente.
- [ ] Consulta de horários respeita expediente e reservas existentes.
- [ ] Datas inválidas e horários passados são recusados.
- [ ] O backend impede sobreposição de agendamentos.
- [ ] Novas solicitações são registradas como pendentes.
- [ ] Cadastro, login, logout e sessão de cliente funcionam.
- [ ] A cliente visualiza apenas os próprios agendamentos.
- [ ] O painel Diva exige autenticação administrativa.
- [ ] A administradora consegue confirmar, recusar e concluir atendimentos.
- [ ] A conclusão exige forma de pagamento.
- [ ] Despesas exigem valor, categoria e justificativa válida.
- [ ] Indicadores financeiros e meta anual são atualizados corretamente.
- [ ] Recompensas são liberadas a cada cinco atendimentos concluídos elegíveis.
- [ ] Descontos promocionais e de fidelidade são calculados no servidor.
- [ ] Eventos podem ser criados, editados, pausados e reativados.
- [ ] Indique e Ganhe permanece identificado como recurso em preparação.

## 🛣️ Próximas evoluções

- Implementar verificação segura de WhatsApp para reivindicação de agendamentos antigos.
- Finalizar o programa Indique e Ganhe.
- Ampliar a cobertura de testes automatizados para agenda, descontos, fidelidade e financeiro.
- Evoluir permissões e auditoria das operações administrativas.
- Consolidar o processo de migrações do banco.
- Aprimorar relatórios e indicadores de gestão.

## 🤝 Contribuição

1. Faça um fork do repositório.
2. Crie uma branch para sua alteração:

   ```bash
   git switch -c feature/minha-melhoria
   ```

3. Mantenha os commits objetivos e focados.
4. Execute lint e build antes de abrir um Pull Request.
5. Descreva o contexto, a solução e os passos para validação.

Sugestões e problemas podem ser registrados nas [Issues do GitHub](https://github.com/DevDonov4n/Nails/issues).

## 👨‍💻 Desenvolvimento

Projeto desenvolvido por **Donovan Bueno** para a operação digital da Nails by Samara.

- GitHub: [@DevDonov4n](https://github.com/DevDonov4n)
- Repositório: [DevDonov4n/Nails](https://github.com/DevDonov4n/Nails)

---

<p align="center">Feito com cuidado, tecnologia e 💗 para a Nails by Samara.</p>
