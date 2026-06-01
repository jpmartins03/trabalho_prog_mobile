# Trabalho Final — ProgMov 2026

**Disciplina:** Programação para Dispositivos Móveis — FACOM/UFMS  
**Professora:** Ana Karina  
**Projeto:** PokeTrainer — aplicativo Android para treinadores Pokémon  
**Base:** incrementação do Trabalho 2 (`Trabalho1_java_v01`)

---

## 1. Alunos do grupo

João Pedro Martins Montera

---

## 2. Especificações

### 2.1 Visão geral do software

O **PokeTrainer** é um aplicativo Android voltado a fãs de Pokémon que desejam gerenciar sua coleção pessoal de criaturas capturadas. O treinador cria uma conta com foto de perfil, autentica-se no sistema e passa a registrar, consultar, editar e excluir Pokémons associados à sua conta.

O Trabalho 2 já entregou a estrutura básica: login, cadastro com câmera, banco de dados Room (`usuarios` e `pokemons`), listagem de Pokémons capturados, tela de captura por tipo, perfil do usuário com reprodução de sons e alteração de senha.

O **Trabalho 3 (Trabalho Final)** incrementa esse projeto para atender aos requisitos obrigatórios da disciplina: segurança (hash de senha, validações, testes de caixa preta), enriquecimento das telas de cadastro (imagens via galeria/HTTP, áudio/vídeo), tela de favoritos/pontuação, splash screen, notificações, requisições HTTP, mapa/localização e melhorias de usabilidade e acessibilidade.

---

### 2.2 Papéis e usuários

| Papel | Descrição | Permissões |
|-------|-----------|------------|
| **Visitante (não autenticado)** | Pessoa que abre o app pela primeira vez ou não possui sessão ativa | Acessar tela de login; cadastrar nova conta; solicitar recuperação de senha; **não** acessar telas internas (Meus Pokémons, Capturar, Perfil, Favoritos) |
| **Treinador (usuário autenticado)** | Usuário cadastrado e logado no sistema | Visualizar nome e foto no perfil; capturar Pokémons; listar, buscar, renomear e soltar Pokémons da própria coleção; marcar Pokémons como favoritos; consultar pontuação; alterar senha; ouvir sons dos Pokémons; adicionar imagens (galeria ou URL) e mídias aos cadastros |

> Todos os treinadores têm o mesmo perfil de acesso. Não há papéis administrativos nesta versão.

---

### 2.3 Requisitos funcionais

#### RF01 — Autenticação e cadastro de usuários

| Aspecto | Descrição |
|---------|-----------|
| **Usuários** | Visitante (cadastro/login); Treinador (uso autenticado) |
| **Entradas** | Nome, e-mail, senha, foto (câmera ou galeria do celular) |
| **Processamento** | Validar campos obrigatórios e formato de e-mail; exigir senha forte (mín. 8 caracteres, letras maiúsculas/minúsculas, números e símbolo); armazenar hash da senha (não texto puro); converter foto para Base64 e persistir no Room; impedir login de usuário não cadastrado ou com credenciais inválidas |
| **Saídas** | Mensagens de erro/sucesso (Toast ou Snackbar); redirecionamento para tela principal após login; exibição de nome e foto do treinador na tela seguinte |

**Situação atual (Trabalho 2):** login, cadastro com câmera e foto em Base64 já existem.  
**Incrementação (Trabalho 3):** validação de e-mail, senha forte, hash de senha, bloqueio de acesso sem login, recuperação de senha por palavra-chave/código (e-mail ou mensagem), opção de foto pela galeria.

---

#### RF02 — Recuperação e alteração de senha

| Aspecto | Descrição |
|---------|-----------|
| **Usuários** | Visitante (recuperação); Treinador (alteração autenticada) |
| **Entradas** | E-mail cadastrado + palavra-chave ou código de verificação; nova senha (com validação de força) |
| **Processamento** | Verificar existência do usuário; validar palavra-chave/código; aplicar requisitos de senha forte; atualizar hash no banco |
| **Saídas** | Confirmação de senha alterada; retorno à tela de login |

**Situação atual (Trabalho 2):** alteração de senha simples no perfil (sem validação de força).  
**Incrementação (Trabalho 3):** fluxo de recuperação por e-mail/código; validação de senha forte na alteração.

---

#### RF03 — Cadastro e gestão de Pokémons

| Aspecto | Descrição |
|---------|-----------|
| **Usuários** | Treinador autenticado |
| **Entradas** | Tipo do Pokémon (spinner); nome (gerado ou editado); imagem (galeria, câmera ou URL HTTPS via HTTP); áudio ou vídeo opcional (arquivo local) |
| **Processamento** | Associar Pokémon ao `usuarioId` do treinador logado; buscar imagem remota com requisição HTTP quando informada URL; persistir dados e mídias no Room; listar coleção com imagens; filtrar por tipo; renomear (update); soltar/excluir (delete) |
| **Saídas** | Lista de Pokémons com nome, tipo e imagem; Toast de confirmação; grade/lista atualizada após cada operação |

**Situação atual (Trabalho 2):** captura por tipo, listagem, busca por tipo, renomear e excluir funcionam; imagens fixas nos recursos do app.  
**Incrementação (Trabalho 3):** campo de imagem por URL HTTP; imagem da galeria; armazenamento de áudio/vídeo na tabela; exibir imagens junto com os dados na listagem (RecyclerView/CardView).

---

#### RF04 — Tela de favoritos / pontuação

| Aspecto | Descrição |
|---------|-----------|
| **Usuários** | Treinador autenticado |
| **Entradas** | Toque para favoritar/desfavoritar Pokémon; visualização automática da pontuação |
| **Processamento** | Marcar Pokémons como favoritos no banco; calcular pontuação com base na quantidade de Pokémons capturados (ex.: 10 pts por captura, bônus por favorito) |
| **Saídas** | Tela de favoritos com lista filtrada; tela ou seção de pontuação com total acumulado do treinador |

**Situação atual (Trabalho 2):** não implementado.  
**Incrementação (Trabalho 3):** nova tabela/campo `favorito` em `pokemons`; fragmento de Favoritos e Pontuação.

---

#### RF05 — Perfil do treinador e mídia

| Aspecto | Descrição |
|---------|-----------|
| **Usuários** | Treinador autenticado |
| **Entradas** | Navegação até o perfil; toque nos ícones de Pokémon na grade |
| **Processamento** | Carregar foto e nome do usuário logado; reproduzir arquivo de áudio (`MediaPlayer`) ao tocar na grade |
| **Saídas** | Foto e nome exibidos; reprodução do som do Pokémon selecionado |

**Situação atual (Trabalho 2):** implementado (foto, nome, grade de sons).  
**Incrementação (Trabalho 3):** manter e integrar com demais telas; melhorar acessibilidade (contentDescription, contraste).

---

#### RF06 — Navegação e recursos do sistema

| Aspecto | Descrição |
|---------|-----------|
| **Usuários** | Todos |
| **Entradas** | Toques no menu FAB, itens de menu, botões de navegação |
| **Processamento** | Splash screen na inicialização; navegação por fragmentos; ícone personalizado no Manifest; notificações/alarmes (ex.: lembrete diário para capturar); requisição HTTP à PokeAPI ou URL de imagem; mapa com localização do treinador (opcional: registrar local da última captura) |
| **Saídas** | Transição entre telas; notificação exibida; dados carregados da API; marcador no mapa |

**Situação atual (Trabalho 2):** fragmentos, menu, cores, strings, sons, câmera e Room.  
**Incrementação (Trabalho 3):** Splash Activity; notificações; HTTP (PokeAPI/imagens); Google Maps/localização; ícone customizado.

---

### 2.4 Requisitos não funcionais (Trabalho 3)

| Categoria | Objetivo |
|-----------|----------|
| **Segurança** | Hash de senha (BCrypt ou SHA-256 + salt); sessão protegida; usuário não cadastrado não acessa telas internas |
| **Usabilidade** | Interface consistente, feedback visual claro, confirmação antes de excluir, layout responsivo |
| **Acessibilidade** | `contentDescription` em imagens; tamanhos de fonte adequados; cores com contraste suficiente; suporte a leitor de tela |
| **Testes (caixa preta)** | Cenários documentados: login inválido, e-mail inválido, senha fraca, campos em branco, acesso sem autenticação |

---

### 2.5 Mapa de telas

```
[Splash] → [Login] ⇄ [Cadastro]
              ↓ (login OK)
         [Meus Pokémons] ←→ [Capturar] ←→ [Perfil]
              ↓
         [Favoritos / Pontuação]
```

| Tela | Fragmento/Activity | Status |
|------|-------------------|--------|
| Splash | `SplashActivity` (novo) | A implementar |
| Login | `LoginFragment` | Existe — incrementar validações |
| Cadastro | `CadastroFragment` | Existe — incrementar validações e galeria |
| Meus Pokémons | `FirstFragment` | Existe — incrementar imagens na lista |
| Capturar | `SecondFragment` | Existe — incrementar HTTP e mídia |
| Perfil | `ThirdFragment` | Existe — incrementar recuperação de senha |
| Favoritos / Pontuação | `FavoritosFragment` (novo) | A implementar |

---

### 2.6 Modelo de dados (Room)

**Tabela `usuarios`** (existente — incrementar)

| Campo | Tipo | Observação |
|-------|------|------------|
| id | INTEGER (PK) | Auto-incremento |
| nome | TEXT | Obrigatório |
| email | TEXT | Único, validado |
| senha | TEXT | Hash (substituir texto puro) |
| foto | TEXT | Base64 da imagem |
| palavra_chave | TEXT | Novo — recuperação de senha |

**Tabela `pokemons`** (existente — incrementar)

| Campo | Tipo | Observação |
|-------|------|------------|
| id | INTEGER (PK) | Auto-incremento |
| nome | TEXT | Nome/apelido do Pokémon |
| tipo | TEXT | Fogo, Água, Grama, etc. |
| usuarioId | INTEGER (FK) | Referência ao treinador |
| imagem | TEXT | Novo — Base64 ou caminho/URL |
| audio | TEXT | Novo — caminho do áudio |
| favorito | INTEGER | Novo — 0 ou 1 |
| pontos | INTEGER | Novo — pontuação da captura |

---

### 2.7 Entradas, processamentos e saídas — resumo

| Funcionalidade | Entradas | Processamento | Saídas / Relatórios |
|----------------|----------|---------------|---------------------|
| Login | E-mail, senha | Autenticar contra hash no BD | Sessão do treinador; tela principal |
| Cadastro | Nome, e-mail, senha, foto | Validar, hashear senha, salvar | Conta criada; volta ao login |
| Recuperar senha | E-mail, palavra-chave/código | Verificar identidade, nova senha | Senha redefinida |
| Capturar Pokémon | Tipo, URL imagem (opcional) | HTTP + persistência | Pokémon na coleção |
| Listar / buscar | Filtro por tipo | Query Room por `usuarioId` | Lista com imagens e dados |
| Editar / excluir | Toque curto/longo | Update / Delete no Room | Lista atualizada |
| Favoritos | Toque em favoritar | Update campo `favorito` | Lista de favoritos |
| Pontuação | — | Soma de `pontos` do usuário | Total exibido na tela |
| Perfil | — | Leitura do usuário logado | Nome, foto, sons |
| Mapa | GPS | Obter localização | Marcador no mapa |
| Notificação | Alarme agendado | AlarmManager / NotificationManager | Lembrete ao usuário |

---

## 3. Referência — Requisitos obrigatórios do PDF

Checklist de conformidade com o Trabalho Final:

- [ ] Testes de caixa preta (login inválido, e-mail, senha forte, campos vazios)
- [ ] Login com cadastro de usuários com foto
- [ ] Hash de senha e senhas fortes
- [ ] Recuperação de senha (palavra-chave ou código)
- [ ] Foto e nome do usuário após login
- [ ] Cadastro de outras tabelas com imagens (galeria + HTTP)
- [ ] Áudio ou vídeo nas tabelas
- [ ] Listar imagens com dados; alterar, excluir e buscar
- [ ] Atividades associadas ao usuário (Pokémons por treinador)
- [ ] Tela de favoritos ou pontuação
- [ ] Splash, ícone no Manifest, BD, RecyclerView/CardView, fragmentos, menu
- [ ] Câmera, notificações, HTTP, mapa/localização

---

## 4. Entrega

| Item | Prazo |
|------|-------|
| Especificação (este README) + link Git/Drive no AVA | 01/06/2026 |
| Projeto completo + apresentação (vídeo ou presencial) | 15/06/2026 às 18:00 |
