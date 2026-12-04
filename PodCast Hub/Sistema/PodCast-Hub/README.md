# PodCast Hub

Sistema web acadêmico para gerenciamento de podcasts/programas e dos episódios vinculados a cada programa. Projeto da Fase 2 (Backend com PHP e MySQL), desenvolvido no contexto do Curso Técnico em Desenvolvimento de Sistemas do SENAI A. Jacob Lafer.

## 1. Funcionalidades presentes no código

- Autenticação de usuário com `password_hash`/`password_verify` e sessão.
- Controle de acesso às páginas internas e logout via POST.
- CRUD de podcasts: nome, podcaster/apresentador, descrição, categoria, plataforma e capa.
- CRUD de episódios vinculados a um podcast: título, número, temporada, descrição, data, duração, link externo e capa.
- Regra de integridade: um podcast com episódios vinculados não pode ser excluído.
- Upload de capas JPG/PNG com validação de MIME, limite de 5 MB, limite de 20 megapixels e redimensionamento proporcional até 300 × 300 px usando GD.
- Catálogo de episódios com busca geral por título, descrição, podcast e podcaster, filtros combináveis por podcast e categoria.
- Consultas preparadas MySQLi, escape de saída com `htmlspecialchars` e tokens CSRF nos formulários de alteração.

**Limite conhecido:** o código fornecido não implementa filtros de ano ou plataforma no catálogo, nem apresenta link oficial separado para a página do podcast. O painel exibe dois indicadores: total de podcasts e total de episódios.

## 2. Tecnologias

- PHP 8.x (procedural) e MySQLi;
- MySQL/MariaDB com InnoDB e `utf8mb4`;
- HTML5 e CSS3;
- Apache/XAMPP;
- extensão PHP GD para processamento de imagens.

O sistema usa pequenos eventos JavaScript inline do navegador para confirmação de exclusão e envio automático de filtro em uma tela; não utiliza bibliotecas ou frameworks JavaScript.

## 3. Estrutura

```text
PodCast-Hub/
├── assets/
│   ├── favicon.svg
│   ├── logo.svg
│   └── placeholder-cover.svg
├── img/                         # capas enviadas e imagens de demonstração
│   └── .htaccess                # bloqueio de execução de scripts
├── .htaccess                    # sem listagem e bloqueio de arquivos internos
├── bd.sql                       # criação do banco e tabelas
├── conexao.php                  # conexão MySQLi
├── funcoes.php                  # sessão, CSRF, escape e upload
├── valida_sessao.php            # proteção de páginas internas
├── login.php                    # autenticação
├── logout.php                   # encerramento da sessão
├── index.php                    # painel principal
├── cadastro_podcast.php         # CRUD de podcasts
├── cadastro_episodio.php        # CRUD de episódios
├── listagem_episodios.php       # catálogo e filtros
├── geraSenha.php                # gerador CLI de hash bcrypt
├── styles.css                   # identidade visual e responsividade
├── CHECKLIST_TESTES.md          # roteiro para validação manual
└── README.md
```

## 4. Instalação no XAMPP (Windows)

1. Copie a pasta `PodCast-Hub` para `C:\xampp\htdocs\`.
2. Abra o painel do XAMPP e inicie Apache e MySQL.
3. No `php.ini`, confirme que as extensões `mysqli`, `gd` e `fileinfo` estão habilitadas. Reinicie o Apache após alterar o arquivo.
4. Acesse `http://localhost/phpmyadmin`.
5. Importe o arquivo `bd.sql`. Ele cria o banco `podcast_hub`, as tabelas e o usuário de demonstração.
6. Confira as credenciais em `conexao.php`. Por padrão, o exemplo mantém `root` e a senha local informada no arquivo. Ajuste o campo `$password` para a senha configurada no seu MySQL ou utilize `DB_HOST`, `DB_USER`, `DB_PASS` e `DB_NAME` como variáveis de ambiente.
7. Abra `http://localhost/PodCast-Hub/login.php`.

## 5. Acesso de demonstração

- Usuário: `admin`
- Senha: `123`

Essas credenciais são exclusivamente para a demonstração local do projeto. Não utilize esse acesso em um servidor público.

## 6. Banco de dados

- `usuarios`: contas de acesso (`id`, `usuario`, `senha`).
- `podcasts`: dados do programa e do apresentador (`id`, `nome`, `podcaster`, `descricao`, `categoria`, `plataforma`, `imagem`, `criado_em`).
- `episodios`: dados do episódio (`id`, `podcast_id`, `titulo`, `numero`, `temporada`, `descricao`, `data_publicacao`, `duracao`, `link_externo`, `imagem_capa`, `criado_em`).

Relacionamento: `podcasts.id` (1) para `episodios.podcast_id` (N), com `ON DELETE RESTRICT` e `ON UPDATE CASCADE`.

## 7. Testes e evidências

O arquivo `CHECKLIST_TESTES.md` contém os cenários que devem ser executados no XAMPP. Os materiais recebidos não incluem evidências completas que comprovem a execução de todos os testes. Portanto, os itens do checklist começam como **A executar**; atualize o status somente depois de testar.

## 8. Limitações conhecidas

- Sem player de áudio ou armazenamento de arquivos MP3.
- Sem cadastro público de usuários ou recuperação de senha pela interface.
- Sem paginação nas listagens.
- O catálogo filtra por podcast e categoria; não implementa filtros por ano e plataforma.
- Não há hospedagem externa ou configuração de produção incluída.

## 9. Segurança e publicação

O projeto foi preparado para execução local acadêmica. Antes de qualquer implantação pública, devem ser configurados HTTPS, credenciais fora do código, uma senha administrativa forte, política de backup, logs, controle de tentativas de login, revisão das regras Apache e testes de segurança.

---

**Projeto acadêmico - SENAI A. Jacob Lafer - Grupo 6 - 2026.**
