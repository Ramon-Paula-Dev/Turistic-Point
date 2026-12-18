# Turistic Point

Aplicação web acadêmica com React, React Router e Supabase. O fluxo de entrada reúne cadastro, login e saída da conta. A integração com o Supabase fica em [supabaseClient.js](src/Service/supabaseClient.js).

## Ambiente local

Use Node.js 22.12+ e npm. Crie um projeto Supabase de desenvolvimento com o esquema e as políticas de acesso da equipe. A instalação do frontend não provisiona o banco.

```sh
npm install
cp .env.example .env.local
```

Defina VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY em .env.local. As variáveis VITE ficam acessíveis ao navegador. Use apenas a chave pública anônima, nunca uma chave administrativa. Revise as políticas de acesso antes de inserir dados.

Execute `npm run dev` e abra o endereço informado pelo Vite. Para validação estática e empacotamento, execute `npm run lint` e `npm run build`.

## Demonstração

Com dados fictícios, cadastre uma conta, confira o comportamento para cadastro duplicado, faça login e encerre a sessão. Confirme que as telas restritas continuam protegidas após atualizar a página.

## Arquitetura

- [Rotas da aplicação](src/Front/App.jsx)
- [Telas e navegação](src/Front/Pages)
- [Cliente Supabase](src/Service/supabaseClient.js)

Projeto acadêmico em equipe. A demonstração online depende de configuração e testes das políticas do banco. Use apenas dados fictícios em qualquer ambiente de demonstração.
