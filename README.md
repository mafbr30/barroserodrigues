# B&R Advocacia — Landing Page

Site estático (HTML/CSS/JS puro, sem build), mobile-first.

## Estrutura

```
index.html
css/styles.css
js/main.js
assets/img/      -> fotografias reais entram aqui
```

## Pendências antes de publicar

Pontos marcados com `SUBSTITUIR` no código:

- Fotografia do escritório (`.escritorio__photo`)
- Link real do LinkedIn (rodapé)
- Favicon definitivo

## Dados já preenchidos

- Marca: B&R Advocacia (Caius Barros + Yuri Rodrigues)
- Fotos: hero (`hero.jpg`), Caius (`caius-barros.jpg`) e Yuri (`yuri-rodrigues.jpg`) em `assets/img/`
- Telefone/WhatsApp: (83) 99167-2056
- E-mail: caiusbarrosadvogado@gmail.com
- Endereço: Rua Manoel Pereira de Araújo, 48, Centro, Campina Grande - PB, 58400-210
- Instagram da banca: instagram.com/barroserodrigues
- Instagram individual: @caiusbarros (Caius) e @yurirodrigues_adv (Yuri)

## Rodar localmente

Basta abrir `index.html` no navegador, ou servir a pasta com qualquer servidor estático, por exemplo:

```
npx serve .
```

## Publicar no GitHub

```
git init
git add .
git commit -m "Landing page inicial"
git branch -M main
git remote add origin <url-do-repositorio>
git push -u origin main
```

## Conectar ao Vercel

1. Acesse vercel.com e importe o repositório do GitHub.
2. Framework preset: **Other** (site estático, sem build necessário).
3. Root Directory: raiz do projeto.
4. Deploy.
