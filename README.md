# ZP Pay — Página de Política de Privacidade (provisória)

Página estática HTML para hospedar a Política de Privacidade do ZP Pay em uma URL pública que o **Googlebot consiga ler** (sem JavaScript).

## Por que essa página existe

O site oficial `www.zppay.com.br` é um SPA React. Toda rota retorna o mesmo HTML vazio (`<div id="root"></div>`) — o conteúdo só aparece depois que o JS executa. Como Googlebot não executa JS no Play Console, ele rejeita a URL como "Política de Privacidade inválida" (erro recebido no envio da versão 18/1.0.1).

Esta página é uma **solução provisória** até o time do site adicionar SSR ou uma rota estática real.

## Hospedar no GitHub Pages (5 minutos)

### 1. Criar repositório

No GitHub da organização **meloz-tech** (ou conta pessoal autorizada):

```bash
# Nome sugerido do repo: zppay-legal
# Visibilidade: PUBLIC (obrigatório pra GitHub Pages grátis)
```

### 2. Push do conteúdo

```bash
# Dentro da pasta zppay-pages/
cd /home/caique/projects/zp-pay-app-flutter/docs/legal/zppay-pages

git init -b main
git add index.html README.md
git commit -m "feat: provisional privacy policy page for ZP Pay"
git remote add origin git@github.com:meloz-tech/zppay-legal.git
git push -u origin main
```

### 3. Ativar GitHub Pages

1. Acesse o repo `meloz-tech/zppay-legal` no GitHub
2. **Settings** → **Pages** (menu lateral)
3. **Source**: `Deploy from a branch`
4. **Branch**: `main` | **Folder**: `/ (root)`
5. **Save**

Em ~1 min a URL fica disponível em:

```
https://meloz-tech.github.io/zppay-legal/
```

### 4. Verificar que está OK

```bash
curl -s https://meloz-tech.github.io/zppay-legal/ | wc -c
# Deve retornar ~10000 bytes (página completa, não 454 do SPA vazio)

curl -s https://meloz-tech.github.io/zppay-legal/ | grep -c "LGPD"
# Deve retornar >= 1 (palavra LGPD presente)
```

### 5. Atualizar Play Console

1. Play Console → **Conteúdo do app** → **Política de privacidade**
2. Trocar URL atual `https://zppay.com.br/politica-privacidade.html`
3. Por `https://meloz-tech.github.io/zppay-legal/`
4. **Salvar**
5. Voltar em **Visão geral da publicação** → **Enviar para revisão**

## Quando substituir essa solução

Quando o time do site adicionar uma rota estática real em `www.zppay.com.br/politica-privacidade` (não SPA), basta:

1. Voltar no Play Console
2. Atualizar URL pra `https://www.zppay.com.br/politica-privacidade`
3. Resubmeter

O repo `zppay-legal` pode ficar como backup ou ser arquivado.

## Como testar localmente

```bash
cd /home/caique/projects/zp-pay-app-flutter/docs/legal/zppay-pages
python3 -m http.server 8000
# Abrir http://localhost:8000 no navegador
```

## Conteúdo idêntico ao site oficial

O texto é **palavra-por-palavra igual** ao que aparece em `www.zppay.com.br/politica-privacidade` (extraído do HTML renderizado pelo React). Sem modificações de conteúdo legal — só apresentação estática.

## Não é commit do app

Esta pasta `docs/legal/zppay-pages/` é só um **template fonte** para ser copiada pro repo separado `meloz-tech/zppay-legal`. Não precisa estar no repo do app.
