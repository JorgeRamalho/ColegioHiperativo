# Colégio Faculdade Hiperativo

Portal institucional para famílias e estudantes que buscam formação do Ensino Fundamental ao Mestrado.

🌐 **Site:** [https://colegiohiperativo.vercel.app/](https://colegiohiperativo.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/ColegioHiperativo](https://github.com/JorgeRamalho/ColegioHiperativo)

## Sobre

O Colégio Faculdade Hiperativo apresenta a escola, os cursos e as atividades esportivas em um único portal, e permite matrícula, cadastro e contato com a secretaria. O diferencial é a trajetória contínua — do Ensino Fundamental ao Mestrado — com confirmação de e-mail e acompanhamento da matrícula pelo próprio usuário.

## Funcionalidades

- Página inicial com carrossel do campus, página institucional, cursos do Ensino Fundamental ao Mestrado e 9 modalidades esportivas
- Matrícula em etapas, com validação de CPF, telefone e CEP, dados do responsável e número de protocolo
- Cadastro de aluno, responsável, professor e funcionário, com confirmação da conta por e-mail
- Login, portal do usuário para consultar matrículas e área da secretaria para listar inscrições
- Formulário de contato e captação de interesse no rodapé
- Página de política de privacidade

## Tecnologias

- React 18 e TypeScript
- Vite e React Router
- HTML e CSS
- Node.js e Express na API
- PostgreSQL
- Playwright nos testes de ponta a ponta e Vitest na API

## Como executar

O front-end sobe com os scripts da raiz:

```bash
git clone https://github.com/JorgeRamalho/ColegioHiperativo.git
cd ColegioHiperativo
npm install
npm run dev
```

O aplicativo abre em `http://localhost:5173`.

Matrícula, cadastro, login e contato usam a API na porta `3001`. O PostgreSQL sobe com `npm run db:up` (Docker, a partir do repositório de infra). Ajuste as variáveis em `api/.env.example` antes de iniciar a API:

```bash
cp api/.env.example api/.env
npm run api:install
npm run api:dev
```

## Estrutura do projeto

O mapa completo está em [docs/estrutura-do-projeto.md](docs/estrutura-do-projeto.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Código-fonte do front-end |
| `api/` | API em Node.js |
| `public/` | Imagens e arquivos estáticos |
| `docs/` | Documentação extra |
| `e2e/` | Testes de ponta a ponta |
| `config/` | Configuração do Vite, TypeScript e Playwright |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
