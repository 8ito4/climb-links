# Climb Services - Portal de Formulários

Portal web para acesso rápido aos formulários da Climb Services.

## 🚀 Deploy na Vercel

### Opção 1: Via CLI da Vercel

1. Instale a CLI da Vercel (se ainda não tiver):
```bash
npm i -g vercel
```

2. Faça login:
```bash
vercel login
```

3. Deploy:
```bash
vercel
```

4. Para produção:
```bash
vercel --prod
```

### Opção 2: Via GitHub/GitLab/Bitbucket

1. Faça push do código para um repositório Git
2. Acesse [vercel.com](https://vercel.com)
3. Conecte seu repositório
4. A Vercel detectará automaticamente e fará o deploy

### Opção 3: Via Interface Web

1. Acesse [vercel.com](https://vercel.com)
2. Clique em "Add New Project"
3. Faça upload da pasta do projeto ou conecte um repositório Git

## 📁 Estrutura do Projeto

```
climb-forms/
├── index.html      # Página principal
├── image.png       # Logo da empresa
├── vercel.json     # Configuração do Vercel
└── package.json    # Metadados do projeto
```

## 🛠️ Desenvolvimento Local

Para rodar localmente:

```bash
python3 -m http.server 8004
```

Ou usando npm:

```bash
npm run dev
```

Acesse: http://localhost:8004

## 📝 Notas

- O projeto é um site estático, não requer build
- A Vercel serve os arquivos diretamente
- Cache configurado para otimização de performance

