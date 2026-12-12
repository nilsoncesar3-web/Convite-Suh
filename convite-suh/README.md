# Convite de aniversário da Suylane Sobral (Suh ou Suy) — 34 anos

Site de convite em página única (`index.html`), sem dependências.

- Data: sábado, 2 de janeiro de 2027, às 19h
- Local: Restaurante Carneiro da Zefinha, R. Prof. Clemente Fortes, 2260, São Cristóvão, Teresina, PI
- Confirmação de presença até 27/12/2026, via WhatsApp
- Lista de presentes (livros) na Amazon

## Convite personalizado
Termine o link com `#nome-do-convidado`, por exemplo `.../#maria-silva`.

## Estrutura
- `index.html`: a página do convite
- `assets/`: fotos (capa e galeria)
- `vercel.json`: cache das fotos e cabeçalhos (convite fora do Google)

## Publicar na Vercel
Não precisa de build nem de configuração: é um site estático.

1. Envie este repositório para o GitHub:
   `git remote add origin https://github.com/SEU-USUARIO/convite-suh.git`
   `git push -u origin main`
2. Em vercel.com, clique em Add New > Project e importe o repositório.
3. Em "Framework Preset" deixe **Other**, sem Build Command e sem Output Directory, e clique em Deploy.

Alternativa pela linha de comando: `npx vercel --prod` dentro da pasta.

## Depois do primeiro deploy
Troque `SEU-PROJETO.vercel.app` pelo endereço real nas tags `og:image` do `index.html` (e, se tiver, pelo domínio próprio). Sem isso, o WhatsApp não mostra a foto de prévia ao compartilhar o link. Depois faça commit e push, e a Vercel publica de novo sozinha.
