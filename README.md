# Scouting Technomancers #26978 (versão com nuvem própria)

Site de scouting que funciona sem o Claude. Hospedagem: GitHub Pages. Banco de dados: Firebase (Firestore), plano gratuito.

## Arquivos
- `index.html`: estrutura e textos
- `style.css`: visual
- `script.js`: funcionamento e logo
- `firebase-config.js`: SUA configuração do Firebase (você edita este)
- `firestore.rules`: regras do banco (você copia para o Firebase)

Todos ficam juntos na mesma pasta.

## Parte 1: criar o banco no Firebase (uns 10 minutos)
1. Entre em https://console.firebase.google.com com uma conta Google e clique em **Criar um projeto** (Add project). Dê um nome (ex: `scouting-technomancers`). Pode desligar o Google Analytics.
2. No menu da esquerda, abra **Criação (Build) > Firestore Database** e clique em **Criar banco de dados**.
3. Escolha um local (ex: `southamerica-east1`, São Paulo) e o modo **produção**. Confirme.
4. Abra a aba **Regras (Rules)**, apague tudo, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
5. Clique na engrenagem ao lado de "Visão geral do projeto" > **Configurações do projeto**. Em "Seus aplicativos", clique no ícone **</>** (Web), dê um apelido e registre. Não precisa marcar o Hosting.
6. O Firebase mostra um bloco `const firebaseConfig = { ... }`. Copie os valores (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId) para o arquivo `firebase-config.js`, no lugar de cada `COLE_AQUI`. Mantenha as aspas.

(Os nomes dos menus podem estar em inglês ou um pouco diferentes, mas a ordem é essa.)

## Parte 2: publicar no GitHub Pages
1. Em github.com, clique em **New repository**, dê um nome (ex: `scouting`), deixe **Public** e crie.
2. Clique em **uploading an existing file**, envie todos os arquivos da pasta (já com o `firebase-config.js` preenchido) e confirme em **Commit changes**.
3. Vá em **Settings > Pages**. Em **Branch**, escolha `main` e `/ (root)`, e salve.
4. Em 1 ou 2 minutos o endereço aparece: `https://SEU-USUARIO.github.io/scouting/`.

Todo mundo que abrir esse endereço vê as mesmas avaliações e pode salvar, sem conta e sem convite.

## Importante
- **Não abra o `index.html` dando dois cliques no computador.** Ele só funciona pelo endereço do GitHub Pages (ou outro servidor), porque usa módulos.
- **Qualquer pessoa com o link pode ler, criar e apagar avaliações.** É o que foi pedido, mas divulgue o link só para a equipe. Os dados do banco ficam visíveis a quem souber o link.
- A chave (`apiKey`) do Firebase aparece no site, e isso é normal: ela não é uma senha. A proteção vem das regras do passo 4.
- O plano gratuito do Firebase tem limite diário de leituras e gravações. Para uma equipe em uma competição costuma ser mais que suficiente, mas confira os limites atuais no site do Firebase.
- Se o topo do site disser "Modo local", o `firebase-config.js` ainda não foi preenchido ou há erro de digitação.
