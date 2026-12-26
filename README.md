# NustrakVerse

Plataforma brasileira de cultura geek, com wiki, quizzes, notícias,
recomendações e temporadas de animes.

**Site no ar:** https://nustrakverse.com.br

> Projeto em alpha, com beta previsto para 01/02/2027.
> O código-fonte é privado. Este repositório apresenta o projeto.

![Página inicial](principal.jpg)

## O que o site faz

- **Wiki** com propostas, revisão, publicação e histórico de versões
- **Quizzes** em 12 modalidades, com tempo por pergunta e rankings
- **Temporadas de animes** com filtros por ano e estação
- **Notícias e recomendações** com rascunho, publicação e arquivamento
- **Painel administrativo** com cargos, permissões e registro de ações
- **Conta do usuário** com login do Google e exclusão em 14 dias
- **Metas públicas** com progresso calculado pelo conteúdo publicado

![Página de metas](metas.jpg)

## Tecnologias

| Área | Ferramentas |
|---|---|
| Back-end | Python, FastAPI, SQLAlchemy, Alembic, Pydantic |
| Front-end | Jinja2, HTML, CSS e JavaScript |
| Banco de dados | SQLite |
| Login | Google OAuth com PKCE |
| Servidor | AWS EC2, Ubuntu, systemd e Caddy |

## Arquitetura

    Navegador → Caddy (HTTPS) → Uvicorn → FastAPI → SQLite

O projeto separa rotas, regras de negócio, modelos, validações
e templates. O banco evolui por migrações.

## Segurança e qualidade

- Proteção CSRF e limite de requisições
- Sessões guardadas em hash no banco
- Permissões verificadas no servidor
- Mais de 800 testes automatizados
- Backup diário e tarefas automáticas de manutenção

## O que aprendi

- Desenvolver um projeto do zero, passando por todas as etapas de desenvolvimento até sua hospedagem.
- Organizar um sistema grande em partes menores
- Tratar dados pessoais pensando na LGPD
- Usar testes para mudar o código com segurança

## Próximos passos

- Personagem do Dia, com ranking de menos tentativas
- Primeira obra completa na wiki
- Perfil com resultados e conquistas

## Autor

**Erik Borges**, da área de backend.

Contato: nustrakverse@gmail.com

---

© 2026 NustrakVerse. Todos os direitos reservados.
