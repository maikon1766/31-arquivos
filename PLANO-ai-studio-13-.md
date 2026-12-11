# 🗺️ Plano macro — ai-studio (13)

> Gerado pelo 🔬 Laboratório em 10/12/2026, 17:01:26.

## 1. Resumo

- **Tipo:** HTML modular (1 página(s), 24 arquivo(s) de código)
- **Arquivos:** 33 (2 🖼 imagem, 1 📄 página, 24 ⚙️ código, 6 📦 outro)
- **Funções encontradas:** 507
- **Problemas:** 3 grave(s) 🔴 · 1 aviso(s) 🟡

**O mais importante agora:** Na página index.html, o botão "🧩" chama PC_EXTRAS(), que não existe em nenhum código que ela carrega.

## 2. Mapa dos arquivos

```
├─ icons/
│  ├─ icon-192.png  (1,0 KB)
│  └─ icon-512.png  (3,2 KB)
├─ js/
│  ├─ ais-tudo.js  (119 linhas)
│  ├─ celular-firme.js  (61 linhas)
│  ├─ conversa-celular.js  (86 linhas)
│  ├─ economico.js  (76 linhas)
│  ├─ editor-projeto.js  (180 linhas)
│  ├─ github-projeto.js  (132 linhas)
│  ├─ kits-terminal.js  (3 linhas)
│  ├─ pacotes.js  (110 linhas)
│  ├─ partes-juntar.js  (108 linhas)
│  ├─ pc-acoes.js  (106 linhas)
│  ├─ pc-extras.js  (331 linhas)
│  ├─ ponte-pai.js  (22 linhas)
│  ├─ receitas.js  (252 linhas)
│  ├─ repo-ais.js  (26 linhas)
│  ├─ rodar-projeto.js  (181 linhas)
│  ├─ saldo-comum.js  (98 linhas)
│  ├─ sk-repo.js  (90 linhas)
│  ├─ tela-compacta.js  (26 linhas)
│  ├─ terminal-chat.js  (72 linhas)
│  ├─ voz-ais.js  (21 linhas)
│  ├─ voz-conversa.js  (202 linhas)
│  └─ zip-indice.js  (50 linhas)
├─ kits/
│  ├─ juntar.py  (67 linhas)
│  ├─ organizar.py  (466 linhas)
│  ├─ servir.py  (119 linhas)
│  ├─ verificar.bat  (34 linhas)
│  ├─ verificar.sh  (41 linhas)
│  └─ voz-francisco.py  (134 linhas)
├─ lib/
│  ├─ jszip.min.js  (14 linhas)
│  └─ segredos.js  (47 linhas)
└─ index.html  (1942 linhas)
```

## 3. Como cada página carrega (a ordem importa)

### index.html — "AI Studio PC"

- Códigos, nesta ordem:
  1. `../lib/jszip.min.js`
  2. `lib/segredos.js`
  3. `js/pc-extras.js`
  4. `js/pc-acoes.js`
  5. `js/zip-indice.js`
  6. `js/ponte-pai.js`
  7. `js/rodar-projeto.js`
  8. `js/editor-projeto.js`
  9. `js/github-projeto.js`
  10. `js/economico.js`
  11. `js/saldo-comum.js`
  12. `js/pacotes.js`
  13. `js/voz-conversa.js`
  14. `js/voz-ais.js`
  15. `js/sk-repo.js`
  16. `js/repo-ais.js`
  17. `js/conversa-celular.js`
  18. `js/partes-juntar.js`
  19. `js/celular-firme.js`
  20. `js/terminal-chat.js`
  21. `js/receitas.js`
  22. `js/tela-compacta.js`
  23. `js/kits-terminal.js`
  24. `js/ais-tudo.js`
- Código escrito dentro da página: 3 bloco(s)
- Botões com ação no HTML: 77

## 4. O que cada arquivo faz

### js/ais-tudo.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$id` | 10 (1 l.) | parte da lógica | — | botaoTema, garantir, kitsNoTerminal, iniciar, barra, botaoCalar |
| `toast` | 11 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `pausa` | 12 (1 l.) | usa tempo | — | garantir, arquivo, mandarProjeto, garantirTerminal, rodar, escreverArquivo |
| `PCX` | 13 (1 l.) | parte da lógica | — | mandar, garantir |
| `NO_PC` | 14 (1 l.) | parte da lógica | — | garantir, arquivo, mandarProjeto, site, juntar, dividir |
| `K` | 15 (1 l.) | parte da lógica | — | site, juntar, dividir, voz, faxina |
| `lerTema` | 32 (1 l.) | carrega · guarda no aparelho | — | aplicarTema, botaoTema |
| `aplicarTema` | 33 (1 l.) | parte da lógica | lerTema | botaoTema |
| `botaoTema` | 35 (6 l.) | guarda no aparelho · liga botões/eventos · desenha/muda a tela | $id, lerTema, aplicarTema, toast | iniciar |
| `escolher` | 43 (1 l.) | liga botões/eventos · desenha/muda a tela | — | projeto |
| `projeto` | 45 (12 l.) | mexe com zip · lê arquivo | escolher, test | site, juntar, dividir, forcar |
| `b64` | 57 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, um, mandar, escreverArquivo |
| `ponte` | 58 (4 l.) | busca dados na internet/servidor · converte dados (JSON) | — | arquivo, mandarProjeto |
| `mandar` | 62 (1 l.) | parte da lógica | PCX | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `garantir` | 63 (6 l.) | parte da lógica | $id, PCX, abrirTerminal, pausa, NO_PC, toast | site, juntar, dividir, voz, ollama, faxina |
| `arquivo` | 69 (9 l.) | parte da lógica | NO_PC, b64, ponte, mandar, pausa | mandarProjeto, site, juntar, dividir, voz, faxina |
| `mandarProjeto` | 78 (6 l.) | parte da lógica | NO_PC, b64, ponte, mandar, pausa, arquivo | site, juntar, dividir, forcar |
| `q` | 84 (1 l.) | parte da lógica | — | juntar, dividir, forcar |
| `ver` | 85 (1 l.) | parte da lógica | open | site, kitsNoTerminal |
| `site` | 87 (3 l.) | usa tempo | garantir, projeto, mandarProjeto, NO_PC, test, open | — |
| `juntar` | 90 (3 l.) | usa tempo | garantir, projeto, mandarProjeto, K, arquivo, NO_PC | abrirPainel |
| `dividir` | 93 (3 l.) | usa tempo | garantir, projeto, mandarProjeto, K, arquivo, NO_PC | pintar |
| `voz` | 96 (2 l.) | parte da lógica | NO_PC, toast, garantir, K, arquivo, mandar | — |
| `ollama` | 98 (2 l.) | parte da lógica | NO_PC, toast, garantir, mandar | — |
| `faxina` | 100 (2 l.) | parte da lógica | NO_PC, toast, garantir, K, arquivo, mandar | fazer, instalar |
| `forcar` | 102 (2 l.) | parte da lógica | garantir, projeto, test, toast, mandarProjeto, NO_PC | — |
| `kitsNoTerminal` | 105 (9 l.) | liga botões/eventos · desenha/muda a tela | $id, toast, ver | — |
| `iniciar` | 115 (1 l.) | começa o app · usa tempo | botaoTema, $id | — |

### js/celular-firme.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `estreito` | 15 (1 l.) | parte da lógica | — | — |
| `arrumar` | 31 (17 l.) | desenha/muda a tela | test | iniciar |
| `iniciar` | 50 (5 l.) | começa o app · usa tempo | arrumar | — |

### js/conversa-celular.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `nomeDo` | 31 (5 l.) | parte da lógica | — | baixar, embrulhar |
| `abrir` | 37 (1 l.) | importa/abre · desenha/muda a tela | toggle | escolherFonte, menuRepo, abrirFerramentas, fazer, instalar |
| `baixar` | 38 (5 l.) | exporta/baixa · desenha/muda a tela · baixa arquivo · usa tempo | nomeDo | clique, rodar, painel, pintar |
| `verTudo` | 43 (1 l.) | desenha/muda a tela | toggle | encurtar |
| `alternar` | 44 (1 l.) | guarda no aparelho | toggle | — |
| `embrulhar` | 46 (14 l.) | parte da lógica | nomeDo | comecar |
| `encurtar` | 61 (7 l.) | liga botões/eventos · desenha/muda a tela | add, verTudo | comecar |
| `botao` | 69 (7 l.) | guarda no aparelho · liga botões/eventos · desenha/muda a tela | add | comecar |
| `comecar` | 76 (8 l.) | usa tempo | embrulhar, botao, encurtar, renderMessages | — |

### js/economico.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `limpo` | 9 (12 l.) | guarda no aparelho · usa tempo | test, save, toast | — |
| `aplicar` | 22 (14 l.) | guarda no aparelho · usa tempo | save, toast | botao, trocar, carregarIdb, load |
| `esc` | 47 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `tok` | 48 (1 l.) | parte da lógica | — | mostrar, pintar, painel, total |
| `mostrar` | 49 (17 l.) | mostra/atualiza na tela · liga botões/eventos · desenha/muda a tela | activeConv, build, tok, esc | abrirPainel |
| `botao` | 66 (7 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | — | comecar |

### js/editor-projeto.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$` | 12 (1 l.) | parte da lógica | — | carregarNoEditor, noTerminal, montar, pCaixa, abrir, pintar |
| `toast` | 13 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `langDe` | 19 (1 l.) | parte da lógica | langFromName | carregarNoEditor |
| `tirarPastaDeFora` | 21 (5 l.) | parte da lógica | — | lerArquivos, doCacaBug |
| `lerArquivos` | 26 (12 l.) | carrega · mexe com zip · lê arquivo | test, tirarPastaDeFora | lidar, escolherFonte |
| `doCacaBug` | 38 (5 l.) | parte da lógica | test, tirarPastaDeFora | escolherFonte, abrirPainel |
| `carregarNoEditor` | 45 (27 l.) | carrega | toast, test, sync, clear, langDe, loadTab | trazerDoPC, lidar, escolherFonte, trazer |
| `projetoDasAbas` | 74 (14 l.) | parte da lógica | sync, test | rodar, baixarZip, mandar |
| `rodar` | 89 (1 l.) | parte da lógica | toast, projetoDasAbas | montar, abrirTerminal, pintar, _bloco, enfeitar |
| `baixarZip` | 90 (7 l.) | exporta/baixa · desenha/muda a tela · baixa arquivo · mexe com zip | projetoDasAbas, toast | montar |
| `mandar` | 106 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `noTerminal` | 97 (18 l.) | usa tempo | sync, toast, $, abrirTerminal, test, escreverArquivo | montar |
| `trazerDoPC` | 115 (9 l.) | busca dados na internet/servidor | toast, carregarNoEditor | escolherFonte |
| `indice` | 124 (4 l.) | desenha/muda a tela | sync | montar |
| `lidar` | 132 (1 l.) | parte da lógica | toast, lerArquivos, carregarNoEditor | escolherFonte |
| `escolherFonte` | 128 (15 l.) | liga botões/eventos · desenha/muda a tela | toast, lerArquivos, carregarNoEditor, lidar, doCacaBug, abrir | montar |
| `montar` | 144 (19 l.) | liga botões/eventos · desenha/muda a tela | $, indice, switchTab, escolherFonte, rodar, noTerminal | — |
| `ehZip` | 165 (1 l.) | parte da lógica | test | — |

### js/github-projeto.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `T` | 12 (1 l.) | parte da lógica | — | pedirToken, abrir, menuRepo, um, trazer, mandar |
| `esc` | 13 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `token` | 14 (5 l.) | guarda no aparelho · converte dados (JSON) | test | gh, abrir, mandar |
| `gh` | 19 (6 l.) | busca dados na internet/servidor · lê arquivo | token | abrir, arvoreDe, blob, um, trazer, mandar |
| `janela` | 25 (6 l.) | liga botões/eventos · desenha/muda a tela | — | pedirToken, abrir, menuRepo |
| `pedirToken` | 31 (7 l.) | guarda no aparelho · liga botões/eventos · converte dados (JSON) | janela, test, T | abrir, mandar |
| `pintar` | 46 (1 l.) | mostra/atualiza na tela · desenha/muda a tela | esc | abrir, menuRepo, painel, digitou, mudou, clique |
| `abrir` | 39 (11 l.) | importa/abre · guarda no aparelho · liga botões/eventos · desenha/muda a tela | token, pedirToken, janela, T, gh, esc | escolherFonte, menuRepo, abrirFerramentas, fazer, instalar |
| `arvoreDe` | 51 (5 l.) | parte da lógica | gh, test | menuRepo |
| `blob` | 56 (1 l.) | parte da lógica | gh | menuRepo, falarNatural, gh |
| `baixarArq` | 57 (1 l.) | exporta/baixa · desenha/muda a tela · baixa arquivo · usa tempo | — | menuRepo |
| `tam` | 58 (1 l.) | parte da lógica | — | pintar, menuRepo, lista, painel, instalar |
| `pintar` | 62 (1 l.) | mostra/atualiza na tela · desenha/muda a tela | esc, tam | abrir, menuRepo, painel, digitou, mudou, clique |
| `menuRepo` | 59 (16 l.) | liga botões/eventos · desenha/muda a tela · mexe com zip | esc, janela, arvoreDe, tam, pintar, abrir | abrir |
| `um` | 81 (1 l.) | parte da lógica | gh, T | trazer, mandar |
| `trazer` | 75 (13 l.) | guarda no aparelho · converte dados (JSON) | T, gh, test, um, carregarNoEditor | menuRepo, painel, instalar |
| `b64` | 106 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, um, mandar, escreverArquivo |
| `um` | 108 (1 l.) | converte dados (JSON) | b64, gh | trazer, mandar |
| `mandar` | 89 (28 l.) | guarda no aparelho · usa tempo · converte dados (JSON) | token, pedirToken, projetoDasAbas, T, test, gh | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `botao` | 119 (6 l.) | liga botões/eventos · desenha/muda a tela | mandar, T | comecar |
| `titulo` | 130 (1 l.) | usa tempo | — | — |

### js/kits-terminal.js

_Biblioteca pronta (código de outra pessoa, espremido). Não precisa mexer._

### js/pacotes.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `ler` | 12 (1 l.) | carrega · guarda no aparelho · converte dados (JSON) | — | texto, textoLigado, pintar, painel, chip, guardar |
| `gravar` | 13 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | — | painel, guardar, pintar, registrar, atualizarPrecos, instalar |
| `noPC` | 14 (1 l.) | parte da lógica | test | texto, comandoDe, rodar, painel |
| `tok` | 15 (1 l.) | parte da lógica | — | mostrar, pintar, painel, total |
| `toast` | 16 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `texto` | 18 (3 l.) | parte da lógica | noPC | textoLigado, pintar, painel, mandar, escutar |
| `texto` | 21 (1 l.) | parte da lógica | — | textoLigado, pintar, painel, mandar, escutar |
| `texto` | 22 (1 l.) | parte da lógica | ler | textoLigado, pintar, painel, mandar, escutar |
| `textoLigado` | 24 (1 l.) | parte da lógica | ler, texto | — |
| `pintar` | 34 (8 l.) | mostra/atualiza na tela · desenha/muda a tela | ler, texto, tok | abrir, menuRepo, painel, digitou, mudou, clique |
| `painel` | 31 (16 l.) | liga botões/eventos · desenha/muda a tela | ler, texto, tok, pintar, chip, gravar | botoes |
| `chip` | 48 (1 l.) | desenha/muda a tela | ler | painel, botoes |
| `chipSaldo` | 49 (1 l.) | desenha/muda a tela | current, S, restante, fmt | botoes |
| `pausa` | 61 (1 l.) | usa tempo | — | garantir, arquivo, mandarProjeto, garantirTerminal, rodar, escreverArquivo |
| `garantirTerminal` | 62 (5 l.) | parte da lógica | abrirTerminal, pausa | rodar, salvar |
| `rodar` | 67 (7 l.) | parte da lógica | test, garantirTerminal, pausa, toast | montar, abrirTerminal, pintar, _bloco, enfeitar |
| `salvar` | 74 (6 l.) | salva | garantirTerminal, escreverArquivo, toast | — |
| `mk` | 102 (1 l.) | liga botões/eventos · desenha/muda a tela | — | botoes |
| `botoes` | 98 (9 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | current, S, painel, mk, chip, chipSaldo | — |

### js/partes-juntar.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$` | 12 (1 l.) | parte da lógica | — | carregarNoEditor, noTerminal, montar, pCaixa, abrir, pintar |
| `toast` | 13 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `esc` | 14 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `lerTam` | 16 (1 l.) | carrega · guarda no aparelho · converte dados (JSON) | — | pintar |
| `gravarTam` | 17 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | — | mudou |
| `dividir` | 18 (4 l.) | parte da lógica | partes | pintar |
| `pCaixa` | 22 (5 l.) | parte da lógica | $, autoResize, toast | clique |
| `baixar` | 27 (1 l.) | exporta/baixa · desenha/muda a tela · baixa arquivo · usa tempo | — | clique, rodar, painel, pintar |
| `copiar` | 28 (1 l.) | copia | toast | clique |
| `abrir` | 31 (11 l.) | importa/abre · liga botões/eventos · desenha/muda a tela | $, pintar | escolherFonte, menuRepo, abrirFerramentas, fazer, instalar |
| `pintar` | 42 (25 l.) | mostra/atualiza na tela · desenha/muda a tela | $, toggle, lerTam, dividir, esc, activeConv | abrir, menuRepo, painel, digitou, mudou, clique |
| `digitou` | 67 (1 l.) | usa tempo | pintar, $ | — |
| `mudou` | 68 (1 l.) | parte da lógica | gravarTam, pintar | — |
| `clique` | 69 (30 l.) | liga botões/eventos · desenha/muda a tela · lê arquivo | $, pintar, pCaixa, copiar, toast, enviarEmPartes | — |
| `botao` | 100 (5 l.) | liga botões/eventos · desenha/muda a tela | $ | comecar |

### js/pc-acoes.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$id` | 9 (1 l.) | parte da lógica | — | botaoTema, garantir, kitsNoTerminal, iniciar, barra, botaoCalar |
| `toast` | 10 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `pausa` | 11 (1 l.) | usa tempo | — | garantir, arquivo, mandarProjeto, garantirTerminal, rodar, escreverArquivo |
| `PC` | 12 (1 l.) | parte da lógica | — | escreverArquivo, precisaLigado, verificar, ollama, modelos, voz |
| `ligado` | 13 (1 l.) | parte da lógica | — | precisaLigado, ligarTerminal |
| `mandar` | 14 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `escrever` | 15 (1 l.) | parte da lógica | — | ollama, saude, temp, npm, ajudaTermux, conectar |
| `b64` | 16 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, um, mandar, escreverArquivo |
| `kit` | 17 (1 l.) | busca dados na internet/servidor · lê arquivo | — | verificar, voz, faxina, barra |
| `escreverArquivo` | 21 (13 l.) | parte da lógica | b64, PC, mandar, pausa | noTerminal, salvar, verificar, voz, faxina, kit |
| `precisaLigado` | 34 (1 l.) | parte da lógica | ligado, PC, toast | verificar, ollama, modelos, voz, faxina, kit |
| `verificar` | 37 (6 l.) | confere | precisaLigado, toast, PC, kit, escreverArquivo, mandar | — |
| `ollama` | 43 (4 l.) | parte da lógica | PC, toast, escrever, test, precisaLigado, mandar | — |
| `modelos` | 47 (1 l.) | parte da lógica | precisaLigado, PC, mandar | — |
| `voz` | 48 (7 l.) | parte da lógica | PC, toast, precisaLigado, kit, escreverArquivo, mandar | — |
| `faxina` | 55 (7 l.) | parte da lógica | PC, saude, precisaLigado, toast, kit, escreverArquivo | fazer, instalar |
| `saude` | 62 (15 l.) | parte da lógica | PC, toast, escrever | faxina |
| `temp` | 77 (1 l.) | parte da lógica | escrever, toast | — |
| `npm` | 78 (1 l.) | parte da lógica | escrever, toast | — |
| `rodar` | 79 (1 l.) | parte da lógica | toast | montar, abrirTerminal, pintar, _bloco, enfeitar |
| `juntar` | 80 (1 l.) | parte da lógica | toast | abrirPainel |
| `kit` | 81 (6 l.) | parte da lógica | precisaLigado, escreverArquivo, PC, mandar | verificar, voz, faxina, barra |
| `bt` | 94 (1 l.) | parte da lógica | — | barra |
| `barra` | 89 (12 l.) | liga botões/eventos · desenha/muda a tela | $id, PC, bt, kit, toast | — |

### js/pc-extras.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$id` | 16 (1 l.) | parte da lógica | — | botaoTema, garantir, kitsNoTerminal, iniciar, barra, botaoCalar |
| `esc` | 17 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `lerPref` | 18 (1 l.) | carrega · guarda no aparelho · converte dados (JSON) | — | fotoEmTexto, registrar, tabelaDesempenho, vozNatural, abrirPainel, enviarEmPartes |
| `gravarPref` | 19 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | — | registrar, abrirPainel, abrir, abrirFerramentas |
| `toast` | 20 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `decodificar` | 23 (8 l.) | parte da lógica | — | lerTexto |
| `fotoEmTexto` | 33 (5 l.) | parte da lógica | lerPref, current | handleAttach |
| `carregarTesseract` | 39 (9 l.) | carrega · desenha/muda a tela | erro | ocr |
| `ocr` | 48 (5 l.) | parte da lógica | carregarTesseract | handleAttach |
| `registrar` | 55 (4 l.) | parte da lógica | lerPref, gravarPref | respond |
| `tabelaDesempenho` | 59 (9 l.) | parte da lógica | lerPref, esc | abrirPainel |
| `vozNatural` | 71 (1 l.) | parte da lógica | lerPref | falarNatural, ligarVoz, abrirPainel |
| `limparTexto` | 73 (1 l.) | apaga/limpa | — | falarNatural |
| `pedacos` | 74 (1 l.) | parte da lógica | — | falarNatural |
| `falarNatural` | 75 (12 l.) | busca dados na internet/servidor · baixa arquivo · converte dados (JSON) | limparTexto, pedacos, vozNatural, blob | ligarVoz |
| `botaoCalar` | 88 (5 l.) | liga botões/eventos · desenha/muda a tela | $id, stopSpeaking, S, saveSoon, toast | fim, ligarVoz |
| `vozBoaDoAparelho` | 93 (1 l.) | fala em voz alta | test | ligarVoz |
| `fim` | 97 (1 l.) | parte da lógica | botaoCalar | ligarVoz, escutar |
| `ligarVoz` | 94 (15 l.) | parte da lógica | botaoCalar, vozNatural, fim, falarNatural, vozBoaDoAparelho, toast | — |
| `abrirPainel` | 111 (25 l.) | importa/abre · liga botões/eventos · desenha/muda a tela | $id, lerPref, tabelaDesempenho, vozNatural, esc, gravarPref | abrirMiniSK |
| `escrever` | 153 (6 l.) | desenha/muda a tela | — | ollama, saude, temp, npm, ajudaTermux, conectar |
| `ajudaTermux` | 161 (7 l.) | liga botões/eventos · desenha/muda a tela · copia | escrever, toast | conectar, abrirTerminal |
| `conectar` | 168 (9 l.) | converte dados (JSON) · conversa ao vivo (WebSocket) | close, escrever, ajudaTermux, send, $id | abrirTerminal |
| `mandar` | 179 (1 l.) | parte da lógica | send | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `rodar` | 181 (1 l.) | parte da lógica | $id, mandar | montar, abrirTerminal, pintar, _bloco, enfeitar |
| `abrirTerminal` | 142 (50 l.) | importa/abre · liga botões/eventos · desenha/muda a tela · copia | $id, close, escrever, toast, ajudaTermux, send | garantir, noTerminal, garantirTerminal, ligarTerminal, rodar, trocar |
| `mandarParaChat` | 206 (6 l.) | conversa com IA/API | $id, toast, autoResize | enviarEmPartes, abrirFerramentas |
| `pegarDaFerramenta` | 212 (9 l.) | parte da lógica | $id | abrirFerramentas |
| `partes` | 221 (10 l.) | parte da lógica | — | dividir, enviarEmPartes |
| `enviarEmPartes` | 232 (18 l.) | parte da lógica | toast, lerPref, partes, mandarParaChat, send, activeConv | clique, abrirFerramentas |
| `abrir` | 259 (1 l.) | importa/abre · desenha/muda a tela | gravarPref, $id, toggle | escolherFonte, menuRepo, abrirFerramentas, fazer, instalar |
| `abrirFerramentas` | 250 (22 l.) | importa/abre · liga botões/eventos · desenha/muda a tela | abrir, $id, gravarPref, toggle, pegarDaFerramenta, mandarParaChat | — |
| `abrirMiniSK` | 274 (5 l.) | importa/abre · usa tempo | lerPref, abrirPainel, $id, toast, open | — |
| `convDe` | 281 (4 l.) | parte da lógica | — | converterBackup |
| `converterBackup` | 285 (19 l.) | converte dados (JSON) | tampar, convDe | ligarImportacao |
| `value` | 311 (1 l.) | parte da lógica | — | — |
| `ligarImportacao` | 304 (18 l.) | importa/abre · lê arquivo · converte dados (JSON) | toast, converterBackup, mergeMemories, save, refreshAll, renderConversations | — |

### js/ponte-pai.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `colar` | 7 (7 l.) | parte da lógica | autoResize, toast | — |
| `avisar` | 19 (1 l.) | parte da lógica | — | — |

### js/receitas.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$id` | 18 (1 l.) | parte da lógica | — | botaoTema, garantir, kitsNoTerminal, iniciar, barra, botaoCalar |
| `toast` | 19 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `esc` | 20 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `pausa` | 21 (1 l.) | usa tempo | — | garantir, arquivo, mandarProjeto, garantirTerminal, rodar, escreverArquivo |
| `ler` | 22 (1 l.) | carrega · guarda no aparelho · converte dados (JSON) | — | texto, textoLigado, pintar, painel, chip, guardar |
| `gravar` | 23 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | toast | painel, guardar, pintar, registrar, atualizarPrecos, instalar |
| `tipoDe` | 33 (7 l.) | parte da lógica | test | rodar, guardar, painel |
| `ehJsDePagina` | 41 (1 l.) | guarda no aparelho · liga botões/eventos | test | — |
| `nomeDe` | 42 (7 l.) | parte da lógica | — | rodar, guardar, pintar |
| `noPC` | 52 (1 l.) | parte da lógica | — | texto, comandoDe, rodar, painel |
| `temTerminal` | 53 (1 l.) | parte da lógica | — | ligarTerminal, rodar, painel |
| `ligado` | 54 (1 l.) | parte da lógica | — | precisaLigado, ligarTerminal |
| `ligarTerminal` | 55 (7 l.) | parte da lógica | temTerminal, ligado, $id, abrirTerminal, pausa | rodar |
| `comandoDe` | 62 (16 l.) | parte da lógica | noPC | rodar |
| `caixaSaida` | 82 (14 l.) | liga botões/eventos · desenha/muda a tela · copia | $id, parar, toast | pythonAqui |
| `parar` | 96 (3 l.) | parte da lógica | $id | caixaSaida, pythonAqui, pararRec, instalar |
| `pythonAqui` | 99 (17 l.) | baixa arquivo · usa tempo | parar, caixaSaida | rodar |
| `baixar` | 116 (4 l.) | exporta/baixa · desenha/muda a tela · baixa arquivo · usa tempo | — | clique, rodar, painel, pintar |
| `rodar` | 123 (24 l.) | parte da lógica | tipoDe, toast, nomeDe, test, ligarTerminal, noPC | montar, abrirTerminal, pintar, _bloco, enfeitar |
| `guardar` | 149 (12 l.) | salva | tipoDe, nomeDe, ler, gravar, toast, pintar | painel, _bloco |
| `painel` | 161 (35 l.) | liga botões/eventos · desenha/muda a tela · lê arquivo · converte dados (JSON) | $id, temTerminal, noPC, sync, toast, guardar | botoes |
| `pintar` | 196 (17 l.) | mostra/atualiza na tela · liga botões/eventos · desenha/muda a tela | $id, ler, esc, nomeDe, rodar, newTab | abrir, menuRepo, painel, digitou, mudou, clique |
| `_bloco` | 228 (1 l.) | parte da lógica | guardar, rodar | — |
| `botao` | 231 (6 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | $id | comecar |

### js/repo-ais.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `z` | 7 (1 l.) | parte da lógica | — | dia |
| `dia` | 7 (1 l.) | parte da lógica | z | pacote |
| `pacote` | 10 (6 l.) | converte dados (JSON) | sync, S, dia | painel, instalar, save |
| `receber` | 16 (7 l.) | lê arquivo · converte dados (JSON) | mergeMemories, save, refreshAll | painel, instalar |
| `botaoAntes` | 23 (1 l.) | parte da lógica | — | pôr, instalar |

### js/rodar-projeto.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `toast` | 10 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `pausa` | 11 (1 l.) | usa tempo | — | garantir, arquivo, mandarProjeto, garantirTerminal, rodar, escreverArquivo |
| `PC` | 12 (1 l.) | parte da lógica | — | escreverArquivo, precisaLigado, verificar, ollama, modelos, voz |
| `termuxLigado` | 13 (1 l.) | parte da lógica | PC | abrirPainel |
| `nomeProj` | 16 (1 l.) | parte da lógica | — | ler, doCacaBug |
| `esc` | 17 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `b64u8` | 18 (1 l.) | parte da lógica | — | dataUri, juntar, servirPC, servirTermux |
| `ler` | 22 (19 l.) | carrega · mexe com zip · lê arquivo | test, nomeProj | texto, textoLigado, pintar, painel, chip, guardar |
| `cacaBug` | 43 (1 l.) | parte da lógica | — | doCacaBug, abrirPainel |
| `doCacaBug` | 44 (9 l.) | parte da lógica | cacaBug, test, nomeProj | escolherFonte, abrirPainel |
| `achar` | 60 (6 l.) | parte da lógica | test, get | cssCom, juntar |
| `dataUri` | 66 (1 l.) | parte da lógica | b64u8 | cssCom, juntar |
| `cssCom` | 67 (1 l.) | parte da lógica | achar, dataUri | juntar |
| `juntar` | 55 (22 l.) | parte da lógica | test, get, b64u8, achar, dataUri, cssCom | abrirPainel |
| `servirPC` | 79 (17 l.) | busca dados na internet/servidor · converte dados (JSON) | b64u8, estado, open | abrirPainel |
| `mandar` | 101 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `servirTermux` | 96 (14 l.) | busca dados na internet/servidor · mexe com zip · lê arquivo | b64u8, mandar, pausa, estado | abrirPainel |
| `estado` | 121 (1 l.) | desenha/muda a tela | — | servirPC, servirTermux, carregar, mostrarInfo, abrirPainel |
| `carregar` | 136 (6 l.) | carrega | estado, ler, mostrarInfo | abrirPainel |
| `mostrarInfo` | 142 (8 l.) | mostra/atualiza na tela · desenha/muda a tela | estado | carregar, abrirPainel |
| `abrirPainel` | 122 (51 l.) | importa/abre · liga botões/eventos · desenha/muda a tela · baixa arquivo | PC, termuxLigado, cacaBug, esc, estado, ler | abrirMiniSK |
| `mostrar` | 173 (5 l.) | mostra/atualiza na tela · liga botões/eventos · desenha/muda a tela | esc | abrirPainel |

### js/saldo-comum.js

- Chama o servidor: `https://openrouter.ai/api/v1/models`

| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `ler` | 11 (1 l.) | carrega · guarda no aparelho · converte dados (JSON) | — | texto, textoLigado, pintar, painel, chip, guardar |
| `gravar` | 12 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | — | painel, guardar, pintar, registrar, atualizarPrecos, instalar |
| `prov` | 24 (1 l.) | parte da lógica | — | preco, registrar, restante, pintar, painel |
| `norm` | 25 (1 l.) | parte da lógica | — | preco, atualizarPrecos |
| `dolar` | 26 (1 l.) | parte da lógica | ler | reais, pintar, painel |
| `geminiPago` | 27 (1 l.) | conversa com IA/API | ler | preco, pintar, painel |
| `preco` | 29 (11 l.) | parte da lógica | prov, geminiPago, test, ler, norm | registrar, pintar, painel |
| `registrar` | 41 (7 l.) | parte da lógica | prov, preco, ler, gravar, linha | respond |
| `fmt` | 48 (1 l.) | parte da lógica | — | chipSaldo, linha, pintar, painel, saldoTexto |
| `reais` | 49 (1 l.) | parte da lógica | dolar | linha |
| `fmtR` | 50 (1 l.) | parte da lógica | — | linha, pintar, painel |
| `restante` | 51 (1 l.) | parte da lógica | ler, prov | chipSaldo, linha, pintar, painel, saldoTexto |
| `linha` | 52 (6 l.) | parte da lógica | restante, fmt, reais, fmtR | registrar |
| `atualizarPrecos` | 58 (6 l.) | mostra/atualiza na tela · busca dados na internet/servidor | norm, ler, gravar | painel |
| `esc` | 64 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `pintar` | 69 (16 l.) | mostra/atualiza na tela · desenha/muda a tela | ler, prov, preco, esc, restante, fmt | abrir, menuRepo, painel, digitou, mudou, clique |
| `painel` | 66 (30 l.) | liga botões/eventos · desenha/muda a tela | ler, prov, preco, esc, restante, fmt | botoes |

### js/sk-repo.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `ler` | 12 (1 l.) | carrega · guarda no aparelho · converte dados (JSON) | — | texto, textoLigado, pintar, painel, chip, guardar |
| `gravar` | 13 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | — | painel, guardar, pintar, registrar, atualizarPrecos, instalar |
| `esc` | 14 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `tam` | 15 (1 l.) | parte da lógica | — | pintar, menuRepo, lista, painel, instalar |
| `gh` | 17 (6 l.) | busca dados na internet/servidor · converte dados (JSON) | ler, blob | abrir, arvoreDe, blob, um, trazer, mandar |
| `eu` | 23 (1 l.) | parte da lógica | gh | repoPronto, listar, trazer, apagar |
| `repoPronto` | 24 (6 l.) | usa tempo | ler, eu, gh | mandar |
| `b64` | 30 (1 l.) | parte da lógica | — | arquivo, mandarProjeto, um, mandar, escreverArquivo |
| `mandar` | 31 (8 l.) | lê arquivo | repoPronto, ler, gh, b64 | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `listar` | 39 (5 l.) | parte da lógica | eu, ler, gh | lista, painel, instalar |
| `trazer` | 44 (1 l.) | parte da lógica | eu, ler, gh | menuRepo, painel, instalar |
| `apagar` | 45 (1 l.) | apaga/limpa | eu, ler, gh | painel, instalar |
| `pintar` | 53 (9 l.) | mostra/atualiza na tela · desenha/muda a tela | ler, esc | abrir, menuRepo, painel, digitou, mudou, clique |
| `msg` | 62 (1 l.) | desenha/muda a tela | — | lista, painel, instalar |
| `lista` | 63 (8 l.) | desenha/muda a tela | msg, listar, esc, tam | painel, instalar |
| `painel` | 48 (36 l.) | liga botões/eventos · desenha/muda a tela | ler, esc, msg, listar, tam, gravar | botoes |
| `pôr` | 84 (1 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | botaoAntes | instalar |
| `instalar` | 47 (41 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | ler, esc, msg, listar, tam, gravar | — |

### js/tela-compacta.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `aberto` | 14 (1 l.) | guarda no aparelho | — | aplicar, botao |
| `aplicar` | 15 (1 l.) | parte da lógica | aberto, toggle | botao, trocar, carregarIdb, load |
| `botao` | 16 (8 l.) | guarda no aparelho · liga botões/eventos · desenha/muda a tela | aberto, aplicar | comecar |

### js/terminal-chat.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$id` | 13 (1 l.) | parte da lógica | — | botaoTema, garantir, kitsNoTerminal, iniciar, barra, botaoCalar |
| `toast` | 14 (1 l.) | mostra aviso | — | botaoTema, garantir, mandarProjeto, juntar, dividir, voz |
| `ligadoModo` | 16 (1 l.) | guarda no aparelho | — | aplicar, trocar |
| `comandos` | 27 (3 l.) | parte da lógica | test | rodar |
| `rodar` | 30 (9 l.) | usa tempo | comandos, toast, test, $id, abrirTerminal | montar, abrirTerminal, pintar, _bloco, enfeitar |
| `enfeitar` | 39 (11 l.) | liga botões/eventos · desenha/muda a tela | test, rodar | aplicar |
| `aplicar` | 50 (6 l.) | desenha/muda a tela | ligadoModo, toggle, $id, enfeitar | botao, trocar, carregarIdb, load |
| `trocar` | 56 (6 l.) | guarda no aparelho | ligadoModo, aplicar, $id, abrirTerminal, toast | — |
| `botao` | 62 (5 l.) | liga botões/eventos · desenha/muda a tela | $id, aplicar | comecar |

### js/voz-ais.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `sistemaBase` | 8 (1 l.) | parte da lógica | S | sistema, instalar |
| `perguntar` | 9 (5 l.) | conversa com IA/API | current, call | enviar, instalar |
| `falar` | 14 (1 l.) | parte da lógica | speak | enviar, encerrar, instalar |
| `pararFala` | 15 (1 l.) | parte da lógica | stopSpeaking | tocou, parcial, texto, falar, encerrar, instalar |
| `chaves` | 16 (1 l.) | parte da lógica | S | escutar |
| `botaoAntes` | 17 (1 l.) | parte da lógica | — | pôr, instalar |

### js/voz-conversa.js

- Chama o servidor: `https://api.groq.com/openai/v1/audio/transcriptions`

| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `cfg` | 17 (1 l.) | guarda no aparelho · converte dados (JSON) | — | usarGravador, escutar, sistema, abrir, ouvir, enviar |
| `gravar` | 18 (1 l.) | salva · guarda no aparelho · converte dados (JSON) | — | painel, guardar, pintar, registrar, atualizarPrecos, instalar |
| `usarGravador` | 19 (1 l.) | parte da lógica | test, cfg | escutar, abrir, falar, instalar |
| `esc` | 20 (1 l.) | parte da lógica | — | mostrar, pintar, abrir, menuRepo, tabelaDesempenho, abrirPainel |
| `SK` | 21 (1 l.) | parte da lógica | — | ehCaca, fazer, instalar |
| `ehCaca` | 22 (1 l.) | parte da lógica | SK | ACOES, fazer, instalar |
| `PCx` | 23 (1 l.) | parte da lógica | — | fazer, instalar |
| `ACOES` | 25 (3 l.) | parte da lógica | ehCaca | sistema, instalar |
| `saldoTexto` | 28 (6 l.) | parte da lógica | restante, fmt | sistema, fazer, instalar |
| `transcrever` | 36 (15 l.) | busca dados na internet/servidor · lê arquivo · converte dados (JSON) | — | escutar |
| `fim` | 56 (1 l.) | parte da lógica | close | ligarVoz, escutar |
| `nivel` | 63 (1 l.) | parte da lógica | — | escutar |
| `mandar` | 86 (1 l.) | parte da lógica | texto | arquivo, mandarProjeto, site, juntar, dividir, voz |
| `parar` | 91 (1 l.) | parte da lógica | — | caixaSaida, pythonAqui, pararRec, instalar |
| `escutar` | 52 (41 l.) | usa tempo | usarGravador, erro, close, fim, nivel, transcrevendo | ouvir, falar, instalar |
| `$` | 111 (1 l.) | parte da lógica | — | carregarNoEditor, noTerminal, montar, pCaixa, abrir, pintar |
| `sistema` | 112 (1 l.) | parte da lógica | sistemaBase, cfg, ACOES, saldoTexto | abrir, enviar, instalar |
| `mudar` | 113 (1 l.) | desenha/muda a tela | $ | ouvir, enviar, parcial, falar, encerrar, instalar |
| `bolha` | 114 (1 l.) | desenha/muda a tela | $ | abrir, erro, ouvir, enviar, encerrar, fazer |
| `mini` | 115 (1 l.) | desenha/muda a tela | toggle, $ | abrir, fazer, instalar |
| `abrir` | 116 (21 l.) | importa/abre · liga botões/eventos · desenha/muda a tela | cfg, esc, $, usarGravador, gravar, mini | escolherFonte, menuRepo, abrirFerramentas, fazer, instalar |
| `fechar` | 137 (1 l.) | abre/fecha janela | encerrar | — |
| `tocou` | 138 (5 l.) | parte da lógica | ouvir, pararFala | — |
| `pararRec` | 143 (1 l.) | parte da lógica | parar | ouvir, falar, encerrar, instalar |
| `parcial` | 146 (1 l.) | desenha/muda a tela | $ | escutar |
| `transcrevendo` | 146 (1 l.) | desenha/muda a tela | $ | escutar |
| `texto` | 147 (1 l.) | parte da lógica | enviar | textoLigado, pintar, painel, mandar, escutar |
| `erro` | 147 (1 l.) | parte da lógica | bolha, encerrar | carregarTesseract, escutar, idb, salvarIdb, reduzirImagem |
| `ouvir` | 144 (6 l.) | desenha/muda a tela | pararRec, mudar, $, cfg, enviar, bolha | tocou, falar, instalar |
| `enviar` | 150 (15 l.) | desenha/muda a tela | $, bolha, test, encerrar, mudar, sistema | texto, ouvir, falar, instalar |
| `parcial` | 167 (1 l.) | parte da lógica | pararFala, mudar | escutar |
| `texto` | 167 (1 l.) | parte da lógica | pararFala, enviar | textoLigado, pintar, painel, mandar, escutar |
| `erro` | 167 (1 l.) | parte da lógica | — | carregarTesseract, escutar, idb, salvarIdb, reduzirImagem |
| `falar` | 165 (5 l.) | parte da lógica | mudar, cfg, usarGravador, pararRec, pararFala, enviar | enviar, encerrar, instalar |
| `encerrar` | 170 (1 l.) | parte da lógica | pararRec, bolha, falar, pararFala, mudar | abrir, fechar, erro, ouvir, enviar, instalar |
| `fazer` | 171 (24 l.) | parte da lógica | saldoTexto, PCx, mini, open, bolha, faxina | enviar, instalar |
| `pôr` | 196 (1 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | botaoAntes | instalar |
| `instalar` | 109 (91 l.) | liga botões/eventos · desenha/muda a tela · usa tempo | sistemaBase, cfg, ACOES, saldoTexto, $, toggle | — |

### js/zip-indice.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `tok` | 21 (1 l.) | parte da lógica | — | mostrar, pintar, painel, total |
| `visiveis` | 31 (1 l.) | parte da lógica | — | pintar |
| `total` | 32 (1 l.) | calcula · desenha/muda a tela | tok | pintar |
| `pintar` | 33 (1 l.) | mostra/atualiza na tela · desenha/muda a tela | visiveis, tok, total | abrir, menuRepo, painel, digitou, mudou, clique |
| `fim` | 36 (1 l.) | parte da lógica | — | ligarVoz, escutar |

### lib/jszip.min.js

_Biblioteca pronta (código de outra pessoa, espremido). Não precisa mexer._

### lib/segredos.js


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `papelJwt` | 9 (7 l.) | converte dados (JSON) | — | so, ehSecreta |
| `so` | 18 (1 l.) | parte da lógica | papelJwt | achar, tampar |
| `achar` | 29 (5 l.) | parte da lógica | so | cssCom, juntar |
| `tampar` | 34 (5 l.) | parte da lógica | so | abrirTerminal, converterBackup |
| `ehSecreta` | 39 (6 l.) | parte da lógica | test, papelJwt | — |

### index.html (script da linha 6)


| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `desligar` | 6 (1 l.) | desenha/muda a tela | — | — |
| `rol` | 6 (1 l.) | parte da lógica | test | — |

### index.html (script da linha 244)

- (sem funções com nome)

### index.html (script da linha 480)

- Chama o servidor: `https://api.anthropic.com/v1/messages`, `https://api.anthropic.com/v1/models?limit=100`

| Função | Linha | O que faz | Chama | É chamada por |
|---|---|---|---|---|
| `$` | 485 (1 l.) | parte da lógica | — | carregarNoEditor, noTerminal, montar, pCaixa, abrir, pintar |
| `est` | 486 (1 l.) | parte da lógica | — | build, updateBar, autoCompact, handleAttach |
| `uid` | 487 (1 l.) | parte da lógica | — | normMemory, handleImport, add, createNew, newTab, closeTab |
| `isMobile` | 488 (1 l.) | parte da lógica | — | load, sendToChat, handleKey, closeOthersMobile, INIT |
| `escapeHtml` | 490 (3 l.) | parte da lógica | — | fillModels, render, codeBox, formatMessage, renderConversations, renderMessages |
| `copyText` | 493 (9 l.) | desenha/muda a tela · copia | toast | copyMsg, copyClean, copyBlock |
| `S` | 543 (1 l.) | parte da lógica | — | chipSaldo, botoes, botaoCalar, pacote, sistemaBase, chaves |
| `activeConv` | 544 (1 l.) | parte da lógica | — | mostrar, pintar, enviarEmPartes, abrirFerramentas, updateBar, compactNow |
| `pacote` | 554 (1 l.) | parte da lógica | — | painel, instalar, save |
| `idb` | 555 (1 l.) | usa o banco do aparelho | open, erro | salvarIdb, lerIdb |
| `salvarIdb` | 556 (1 l.) | salva · mexe no banco de dados | idb, erro, close | save |
| `lerIdb` | 557 (1 l.) | carrega · mexe no banco de dados | idb, get, close | carregarIdb |
| `marcarSalvo` | 558 (1 l.) | desenha/muda a tela | — | save |
| `save` | 559 (12 l.) | salva · guarda no aparelho · converte dados (JSON) | pacote, salvarIdb, marcarSalvo | limpo, aplicar, carregarNoEditor, ligarImportacao, receber, handleImport |
| `carregarIdb` | 572 (9 l.) | carrega · guarda no aparelho | lerIdb, aplicar | INIT |
| `saveSoon` | 581 (1 l.) | salva · usa tempo | — | botaoCalar, onProviderChange, onModelChange, geminiFetch, load, renameConv |
| `load` | 582 (7 l.) | carrega · guarda no aparelho · converte dados (JSON) | aplicar | createNew, confirmNewChat, deleteConv, refreshAll, INIT |
| `aplicar` | 589 (19 l.) | parte da lógica | S | botao, trocar, carregarIdb, load |
| `normMemory` | 608 (4 l.) | parte da lógica | uid | add, mergeMemories |
| `stamp` | 612 (1 l.) | parte da lógica | — | exportAll, exportMemory |
| `download` | 613 (7 l.) | carrega · desenha/muda a tela · baixa arquivo · usa tempo | — | exportAll, exportMemory, exportConvMarkdown, onKey |
| `exportAll` | 620 (9 l.) | exporta/baixa · converte dados (JSON) | sync, S, stamp, download | — |
| `importBackup` | 629 (1 l.) | importa/abre | $ | — |
| `handleImport` | 630 (22 l.) | importa/abre · lê arquivo · converte dados (JSON) | mergeMemories, uid, S, save, refreshAll, toast | — |
| `models` | 659 (5 l.) | parte da lógica | S | fillModels |
| `fillProviders` | 664 (4 l.) | desenha/muda a tela | $, S | init |
| `fillModels` | 668 (10 l.) | desenha/muda a tela | $, models, S, escapeHtml | onProviderChange, onModelChange, refreshModels, init |
| `onProviderChange` | 678 (1 l.) | parte da lógica | S, $, fillModels, saveSoon | — |
| `onModelChange` | 679 (11 l.) | parte da lógica | $, fillModels, S, saveSoon | — |
| `current` | 690 (1 l.) | parte da lógica | $ | chipSaldo, botoes, fotoEmTexto, perguntar, refreshModels, compact |
| `refreshModels` | 691 (11 l.) | mostra/atualiza na tela | current, toast, listModels, S, fillModels, save | — |
| `init` | 702 (1 l.) | começa o app | fillProviders, fillModels | call, refreshAll, INIT |
| `key` | 710 (1 l.) | parte da lógica | S | geminiFetch, anthHeaders, oaHeaders, _openaiCompat, call |
| `baseUrl` | 711 (5 l.) | parte da lógica | S | _openaiCompat, listModels |
| `httpErr` | 716 (7 l.) | lê arquivo · converte dados (JSON) · responde no servidor | — | geminiFetch, _anthropic, _openaiCompat, listModels, webSearch |
| `mergeRoles` | 724 (10 l.) | parte da lógica | — | _gemini, _anthropic |
| `geminiFetch` | 736 (27 l.) | conversa com IA/API · busca dados na internet/servidor | key, S, saveSoon, httpErr, test | _gemini, listModels |
| `_gemini` | 763 (17 l.) | conversa com IA/API · converte dados (JSON) · responde no servidor | mergeRoles, geminiFetch, toast | call0 |
| `anthHeaders` | 782 (5 l.) | parte da lógica | key | _anthropic, listModels |
| `_anthropic` | 787 (24 l.) | busca dados na internet/servidor · guarda no aparelho · lê arquivo · converte dados (JSON) | mergeRoles, test, anthHeaders, httpErr, toast | call0 |
| `oaHeaders` | 813 (7 l.) | parte da lógica | key | _openaiCompat, listModels |
| `_openaiCompat` | 820 (44 l.) | importa/abre · busca dados na internet/servidor · converte dados (JSON) · responde no servidor | baseUrl, key, test, oaHeaders, S, httpErr | call0 |
| `call` | 865 (16 l.) | parte da lógica | call0, test, key, S, save, init | perguntar, compact, memorizeConversation, respond, __consoleHook, test |
| `call0` | 881 (7 l.) | parte da lógica | S, _gemini, _anthropic, _openaiCompat | call |
| `listModels` | 889 (25 l.) | busca dados na internet/servidor · responde no servidor | geminiFetch, anthHeaders, httpErr, S, baseUrl, oaHeaders | refreshModels |
| `webSearch` | 915 (11 l.) | busca dados na internet/servidor · converte dados (JSON) · responde no servidor | S, httpErr | respond |
| `sendable` | 934 (1 l.) | parte da lógica | — | build, updateBar, compact, autoCompact |
| `build` | 936 (21 l.) | parte da lógica | S, getContextBlock, sendable, est, toast | mostrar, respond |
| `updateBar` | 958 (9 l.) | mostra/atualiza na tela · desenha/muda a tela | activeConv, sendable, est, S, $ | renderMessages, collect |
| `compact` | 968 (25 l.) | parte da lógica | S, sendable, current, setTypingStatus, call, save | autoCompact, compactNow |
| `autoCompact` | 994 (6 l.) | parte da lógica | S, sendable, est, compact | respond |
| `compactNow` | 1001 (11 l.) | parte da lógica | activeConv, setLoading, compact, S, toast, renderMessages | — |
| `clear` | 1013 (7 l.) | apaga/limpa | activeConv, save, renderMessages | carregarNoEditor |
| `get` | 1028 (1 l.) | parte da lógica | — | achar, juntar, lerIdb, edit, saveManual, togglePin |
| `isOpen` | 1029 (1 l.) | importa/abre | $ | toggle, render, togglePanel |
| `toggle` | 1031 (5 l.) | parte da lógica | $, isOpen, closeOthersMobile, render | abrir, verTudo, alternar, pintar, abrirFerramentas, aplicar |
| `render` | 1036 (27 l.) | mostra/atualiza na tela · desenha/muda a tela | $, isOpen, activeConv, escapeHtml | toggle, add, saveManual, togglePin, deleteMemory, clearAll |
| `add` | 1063 (6 l.) | parte da lógica | uid, normMemory, save, render | encurtar, botao, abrirPainel, openModal, saveManual, memorizeConversation |
| `openModal` | 1069 (1 l.) | importa/abre · usa tempo | $, add | addManual, edit |
| `addManual` | 1070 (6 l.) | desenha/muda a tela | $, openModal | — |
| `edit` | 1076 (8 l.) | desenha/muda a tela | get, $, openModal | — |
| `closeMemoryModal` | 1084 (1 l.) | abre/fecha janela | $ | saveManual |
| `saveManual` | 1085 (12 l.) | salva | $, activeConv, get, add, save, closeMemoryModal | — |
| `togglePin` | 1097 (1 l.) | parte da lógica | get, save, render | — |
| `deleteMemory` | 1098 (1 l.) | apaga/limpa | save, render | — |
| `clearAll` | 1099 (5 l.) | apaga/limpa | save, render | — |
| `memorizeConversation` | 1104 (22 l.) | parte da lógica | activeConv, toast, current, call, add | newChatAction |
| `memorizeMessage` | 1126 (5 l.) | parte da lógica | activeConv, add, toast | — |
| `getContextBlock` | 1131 (15 l.) | parte da lógica | S | build |
| `mergeMemories` | 1146 (4 l.) | parte da lógica | normMemory | ligarImportacao, receber, handleImport |
| `exportMemory` | 1150 (3 l.) | exporta/baixa · converte dados (JSON) | stamp, download | — |
| `importMemory` | 1153 (1 l.) | importa/abre | $ | — |
| `handleImport` | 1154 (14 l.) | importa/abre · lê arquivo · converte dados (JSON) | mergeMemories, save, render, toast | — |
| `codeBox` | 1176 (11 l.) | parte da lógica | test, escapeHtml | formatMessage |
| `formatMessage` | 1187 (23 l.) | parte da lógica | escapeHtml, codeBox | renderMessages |
| `createNew` | 1215 (7 l.) | parte da lógica | uid, save, load | confirmNewChat, newChatAction, deleteConv, send, refreshAll |
| `load` | 1222 (8 l.) | carrega | $, renderMessages, renderConversations, render, saveSoon, isMobile | createNew, confirmNewChat, deleteConv, refreshAll, INIT |
| `confirmNewChat` | 1230 (5 l.) | conversa com IA/API | activeConv, createNew, load, $, add | — |
| `closeNewChatModal` | 1235 (1 l.) | abre/fecha janela | $ | newChatAction |
| `newChatAction` | 1236 (10 l.) | conversa com IA/API | closeNewChatModal, activeConv, memorizeConversation, createNew | — |
| `renameConv` | 1246 (5 l.) | parte da lógica | activeConv, renderConversations, saveSoon | — |
| `deleteConv` | 1251 (11 l.) | apaga/limpa | load, createNew, save, renderConversations | — |
| `renderConversations` | 1262 (12 l.) | mostra/atualiza na tela · desenha/muda a tela | $, escapeHtml | ligarImportacao, load, renameConv, deleteConv, send, respond |
| `renderMessages` | 1274 (35 l.) | mostra/atualiza na tela · desenha/muda a tela | activeConv, $, current, escapeHtml, updateBar, formatMessage | comecar, compactNow, clear, load, send, respond |
| `showTyping` | 1309 (7 l.) | desenha/muda a tela | $ | respond |
| `setLoading` | 1316 (7 l.) | carrega · desenha/muda a tela | $, toggle | compactNow, respond |
| `sendOrStop` | 1323 (1 l.) | parte da lógica | send | — |
| `send` | 1325 (17 l.) | parte da lógica | $, pintarAnexos, activeConv, createNew, autoResize, renderMessages | conectar, mandar, abrirTerminal, enviarEmPartes, sendOrStop, listen |
| `respond` | 1343 (32 l.) | parte da lógica | setLoading, showTyping, current, autoCompact, $, setTypingStatus | send, regenerate |
| `regenerate` | 1376 (6 l.) | parte da lógica | activeConv, renderMessages, respond | — |
| `copyMsg` | 1382 (1 l.) | parte da lógica | activeConv, copyText | — |
| `speakMsg` | 1383 (1 l.) | parte da lógica | activeConv, speak | — |
| `deleteMsg` | 1384 (5 l.) | apaga/limpa | activeConv, save, renderMessages | — |
| `editMsg` | 1389 (6 l.) | parte da lógica | activeConv, $, save, renderMessages, autoResize | — |
| `pintarAnexos` | 1397 (4 l.) | mostra/atualiza na tela · desenha/muda a tela | $, escapeHtml | send, tirarAnexo, handleAttach |
| `tirarAnexo` | 1401 (1 l.) | parte da lógica | pintarAnexos | — |
| `reduzirImagem` | 1402 (19 l.) | desenha/muda a tela · lê arquivo | erro | handleAttach |
| `lerTexto` | 1423 (1 l.) | carrega | decodificar | abrirZip, handleAttach |
| `abrirZip` | 1424 (24 l.) | importa/abre · mexe com zip | test, lerTexto, langFromName | handleAttach |
| `handleAttach` | 1448 (33 l.) | lê arquivo | $, test, fotoEmTexto, toast, ocr, autoResize | — |
| `exportConvMarkdown` | 1481 (6 l.) | exporta/baixa | activeConv, download | — |
| `box` | 1496 (7 l.) | desenha/muda a tela | — | w, __consoleHook |
| `w` | 1503 (1 l.) | desenha/muda a tela | box | __consoleHook |
| `__consoleHook` | 1494 (22 l.) | liga botões/eventos · desenha/muda a tela · converte dados (JSON) | box, w, call | — |
| `normLang` | 1525 (1 l.) | parte da lógica | — | langFromName, blockToEditor |
| `langFromName` | 1526 (1 l.) | parte da lógica | normLang | langDe, abrirZip, handleAttach, renameTab, handleFileImport |
| `tab` | 1527 (1 l.) | parte da lógica | — | sync, loadTab, onLangChange, copyClean, sendToChat, download |
| `isOpen` | 1528 (1 l.) | importa/abre | $ | toggle, render, togglePanel |
| `open` | 1530 (1 l.) | importa/abre | $, add, closeOthersMobile | ver, site, clique, abrirMiniSK, pintar, servirPC |
| `togglePanel` | 1531 (1 l.) | parte da lógica | isOpen, sync, $, open | carregarNoEditor, clique, sendToChat |
| `toggleWide` | 1532 (1 l.) | parte da lógica | $, toggle | — |
| `sync` | 1533 (1 l.) | parte da lógica | tab, $ | carregarNoEditor, projetoDasAbas, noTerminal, indice, painel, pacote |
| `guessLang` | 1534 (7 l.) | parte da lógica | test | newTab, pasteToEditor, blockToEditor |
| `newTab` | 1541 (8 l.) | parte da lógica | sync, guessLang, uid, loadTab, save | clique, pintar, pasteToEditor, handleFileImport, blockToEditor |
| `loadTab` | 1549 (7 l.) | carrega | tab, $, renderTabs, refreshPreview | carregarNoEditor, newTab, switchTab, closeTab, pasteToEditor, refreshAll |
| `renderTabs` | 1556 (6 l.) | mostra/atualiza na tela · desenha/muda a tela | $, escapeHtml | loadTab, renameTab |
| `switchTab` | 1562 (1 l.) | parte da lógica | sync, loadTab, saveSoon | carregarNoEditor, montar |
| `renameTab` | 1563 (11 l.) | parte da lógica | langFromName, test, $, renderTabs, save, refreshPreview | — |
| `closeTab` | 1574 (10 l.) | abre/fecha janela | sync, uid, loadTab, save | — |
| `onInput` | 1584 (4 l.) | usa tempo | sync, saveSoon, $ | onKey, clear |

_…e mais 51 funções._

## 5. Botões e o que eles chamam

- index.html: "☰" → `MODULE_UI.toggleSidebar()`
- index.html: "select" → `MODULE_Provider.onProviderChange()`
- index.html: "select" → `MODULE_Provider.onModelChange()`
- index.html: "🔄" → `MODULE_Provider.refreshModels()`
- index.html: "＋" → `MODULE_Chat.confirmNewChat()`
- index.html: "💻" → `MODULE_Code.togglePanel()`
- index.html: "🧠" → `MODULE_Brain.toggle()`
- index.html: "🧩" → `PC_EXTRAS.abrirMiniSK()`
- index.html: "⌨️" → `PC_EXTRAS.abrirTerminal()`
- index.html: "⏱" → `PC_EXTRAS.abrirPainel()`
- index.html: "⚙️" → `MODULE_Settings.open()`
- index.html: "⋯" → `MODULE_UI.toggleMenu()`
- index.html: "💾 Exportar backup completo" → `MODULE_UI.toggleMenu();MODULE_Storage.exportAll()`
- index.html: "📂 Importar backup" → `MODULE_UI.toggleMenu();MODULE_Storage.importBackup()`
- index.html: "📝 Baixar conversa (.md)" → `MODULE_UI.toggleMenu();MODULE_Chat.exportConvMarkdown()`
- index.html: "🧪 Testar IA selecionada" → `MODULE_UI.toggleMenu();MODULE_Settings.test()`
- index.html: "input" → `MODULE_Chat.renderConversations()`
- index.html: "＋" → `MODULE_Chat.confirmNewChat()`
- index.html: "✕" → `MODULE_UI.toggleSidebar()`
- index.html: "input" → `MODULE_Chat.renameConv(this.value)`
- index.html: "🔇" → `MODULE_Voice.stopSpeaking()`
- index.html: "📋" → `MODULE_Context.compactNow()`
- index.html: "🧠" → `MODULE_Brain.memorizeConversation()`
- index.html: "✂️" → `MODULE_Context.clear()`
- index.html: "🔊 Ler respostas" → `MODULE_Settings.quick(`
- index.html: "🔀 Proxy grátis" → `MODULE_Settings.quick(`
- index.html: "input" → `document.getElementById(`
- index.html: "input" → `MODULE_Settings.quick(`
- index.html: "🎤" → `MODULE_Voice.toggleMic()`
- index.html: "🗣️" → `MODULE_Voice.toggleConvMode()`
- index.html: "textarea" → `MODULE_UI.handleKey(event)`
- index.html: "📎" → `document.getElementById(`
- index.html: "Enviar ▶" → `MODULE_Chat.sendOrStop()`
- index.html: "+ Aba" → `MODULE_Code.newTab()`
- index.html: "📂 Importar" → `MODULE_Code.importFile()`
- index.html: "👁️ Prévia" → `MODULE_Code.togglePreview()`
- index.html: "⇔" → `MODULE_Code.toggleWide()`
- index.html: "✕" → `MODULE_Code.togglePanel()`
- index.html: "textarea" → `MODULE_Code.onInput()`
- index.html: "🧩 combinar abas" → `MODULE_Code.refreshPreview()`
- index.html: "⤢ só a prévia" → `document.getElementById(`
- index.html: "↻" → `MODULE_Code.refreshPreview()`
- index.html: "↗" → `MODULE_Code.openWindow()`
- index.html: "📋 Copiar" → `MODULE_Code.copyClean()`
- index.html: "📥 Colar" → `MODULE_Code.pasteToEditor()`
- index.html: "💬 Enviar ao chat" → `MODULE_Code.sendToChat()`
- index.html: "⬇️ Baixar" → `MODULE_Code.download()`
- index.html: "🗑️" → `MODULE_Code.clear()`
- index.html: "select" → `MODULE_Code.onLangChange()`
- index.html: "✕" → `MODULE_Brain.toggle()`
- index.html: "input" → `MODULE_Brain.render()`
- index.html: "+ Memória" → `MODULE_Brain.addManual()`
- index.html: "🧠 Memorizar conversa" → `MODULE_Brain.memorizeConversation()`
- index.html: "💾 Backup" → `MODULE_Brain.exportMemory()`
- index.html: "📂 Restaurar" → `MODULE_Brain.importMemory()`
- index.html: "🗑️" → `MODULE_Brain.clearAll()`
- index.html: "input" → `(function(v){v=v.trim();var t=/^(AIza|AQ\.)/.test(v)?`
- index.html: "👁️" → `MODULE_UI.togglePass(`
- index.html: "input" → `document.getElementById(`
- index.html: "▶ Testar" → `MODULE_Voice.test()`
- index.html: "input" → `document.getElementById(`
- index.html: "input" → `document.getElementById(`
- index.html: "Restaurar padrão" → `document.getElementById(`
- index.html: "🧪 Testar IA" → `MODULE_Settings.test()`
- index.html: "Cancelar" → `MODULE_Settings.close()`
- index.html: "💾 Salvar" → `MODULE_Settings.save()`
- index.html: "💾 Manter a conversa salva e abrir novo" → `MODULE_Chat.newChatAction(`
- index.html: "✅ Manter conversa + criar memória no cér" → `MODULE_Chat.newChatAction(`
- index.html: "🧠 Só guardar como memória (apaga a conv" → `MODULE_Chat.newChatAction(`
- index.html: "🗑️ Descartar conversa" → `MODULE_Chat.newChatAction(`
- index.html: "Cancelar" → `MODULE_Chat.closeNewChatModal()`
- index.html: "Cancelar" → `MODULE_Brain.closeMemoryModal()`
- index.html: "💾 Salvar" → `MODULE_Brain.saveManual()`
- index.html: "input" → `MODULE_Code.handleFileImport(event)`
- index.html: "input" → `MODULE_Storage.handleImport(event)`
- index.html: "input" → `MODULE_Brain.handleImport(event)`
- index.html: "input" → `MODULE_Chat.handleAttach(event)`

## 6. Peças de fora, comandos e servidor

**O que o app chama no servidor (4):** `https://openrouter.ai/api/v1/models`, `https://api.groq.com/openai/v1/audio/transcriptions`, `https://api.anthropic.com/v1/messages`, `https://api.anthropic.com/v1/models?limit=100`

## 7. Problemas

- 🔴 Na página index.html, o botão "🧩" chama PC_EXTRAS(), que não existe em nenhum código que ela carrega.
- 🔴 Na página index.html, o botão "⌨️" chama PC_EXTRAS(), que não existe em nenhum código que ela carrega.
- 🔴 Na página index.html, o botão "⏱" chama PC_EXTRAS(), que não existe em nenhum código que ela carrega.
- 🟡 Na página index.html, o código procura 36 id(s) que a página não tem: #tela-firme (em desligar), #__cons (em box, __consoleHook), #root (em docReact), #mao (em pegarDaFerramenta, abrirFerramentas), #zxTotal (em total), #rpEstado (em estado), #rpInfo (em mostrarInfo, abrirPainel), #rpCss (em abrirPainel)…. Podem ser criados depois pelo código — ou podem ser erro.

## 8. Quando algo quebrar, olhe aqui

- **Tela branca / nada funciona:** veja em 7 os 🔴 (nome declarado 2 vezes, erro de escrita, arquivo que não existe). Um só desses trava tudo.
- **Um botão não faz nada:** procure o botão em 5, veja qual função ele chama e ache a função em 4 (e quem ela chama).
- **"404" / "não encontrado" / "Failed to fetch":** veja em 6 o que o app chama no servidor e se a rota existe.
- **"Cannot find module":** pacote faltando no package.json (veja em 7).
- **Funcionava e parou:** compare a versão boa com a ruim em ⚖️ Comparar A × B.

## 9. Pedido pronto para a IA

```
Este é o plano do meu projeto "ai-studio (13)" (HTML modular (1 página(s), 24 arquivo(s) de código)). Leia o plano inteiro antes.
Conserte primeiro os problemas graves (🔴) da seção 7, um de cada vez, me mostrando o arquivo INTEIRO consertado (não me peça para trocar pedaços).
Mantenha o projeto modular (um arquivo por parte) e não mude o que já funciona.
Se precisar ver um arquivo, me peça pelo nome exato que está no mapa (seção 2).
```
