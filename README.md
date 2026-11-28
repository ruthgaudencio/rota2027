# Rota 2027 — app de estudos (GRE + OAB 2ª fase)

App web no mesmo estilo dos seus outros apps (creme + sage/gold/brick, Baloo 2 + Nunito + Quicksand, fita de dias, mantra, abas no topo). Funciona como site e instala como aplicativo. Gera o plano dia a dia a partir das fases, mostra o edital de cada prova, os links e o "quando usar cada recurso", e salva o progresso.

## Arquivos
- `index.html` — o app inteiro.
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — tornam o app instalável e offline.

## Hospedar no GitHub Pages
1. Suba todos os arquivos num repositório (ex.: `rota2027`).
2. Settings → Pages → Branch: main / root → Save.
3. Abre em `https://SEU-USUARIO.github.io/rota2027/`.

## Instalar como app
- iPhone/iPad (Safari): Compartilhar → "Adicionar à Tela de Início".
- Android/Chrome: menu → "Instalar app".
- Computador: ícone de instalar na barra de endereço.

## Sincronizar entre aparelhos (Firebase)
O Firebase (Firestore) é grátis e não pausa o projeto por inatividade. Na aba **Config**:
1. Crie um projeto no Firebase (console.firebase.google.com).
2. Abra **Firestore Database → Criar banco de dados** (modo de produção, região).
3. Na aba **Rules**, cole as regras que aparecem na tela do app e publique.
4. Em **Configurações do projeto → Seus apps → Web (</>)**, copie o **Project ID** e a **apiKey** (a apiKey é pública por design, pode colar).
5. No app: cole Project ID + apiKey + um identificador (ex.: `mari`) e "Salvar e enviar". Em outro aparelho, cole as mesmas três coisas e "Buscar da nuvem".

Sem isso, o progresso fica só no aparelho. A aba Config também tem backup em `.json` (exportar/importar).

## Usar
- **Hoje:** mantra do dia, o plano com checkboxes, "marcar dia como concluído" e navegação ‹ › entre dias.
- **Cronograma:** as fases (a atual destacada) e o calendário; toque num dia para abri-lo em Hoje. A fita no topo mostra dias estudados (sage), hoje (gold) e provas (brick).
- **Edital GRE / Edital OAB:** conteúdo completo + tipos de questão para treinar com IA + quando usar cada recurso.
- **Recursos:** todos os links.

## Ajustar datas
No topo do `<script>` em `index.html`, o bloco `CONFIG` tem as datas. A **1ª prova do GRE está como 08/01 de exemplo** — troque pela data real quando registrar. OAB (28/02) e o resto já estão certos. Para mudar o conteúdo das fases, edite `PHASES`.
