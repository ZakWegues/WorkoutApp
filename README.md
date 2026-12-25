# WorkoutApp

Aplicativo de treinos publicado como [Treinig](https://trenig.vercel.app). Feito com Next.js, React, TypeScript e Supabase.

## Rodar localmente

Requer Node.js e npm.

```bash
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) para acessar a versão local.

## Configuração

Crie um arquivo `.env.local` na raiz do projeto:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Use apenas a chave pública `anon` no app. Nunca coloque uma chave `service_role` em variáveis `NEXT_PUBLIC_`, pois elas ficam disponíveis no navegador.

## Comandos

```bash
npm run dev    # desenvolvimento
npm run lint   # análise estática
npm run build  # build de produção
npm run start  # iniciar o build
```
