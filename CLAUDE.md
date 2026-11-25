# Calculadora de liquidação (Manual de Cálculos da JF): regras do repositório

## Fonte única
- **Este repositório é a única fonte da calculadora.** O `index.html` daqui é o que fica no ar no GitHub Pages (cerca de 1 minuto após o `git push` na `main`).
- **O sistema GP não tem cópia:** a tela "Cálculo de liquidação" do GP mostra este site num quadro (`iframe`). Toda mudança publicada aqui aparece no GP sozinha. Não recriar cópia da calculadora dentro do GP.
- **A cópia local do usuário é só espelho:** o programa semanal de atualização de índices baixa daqui o `index.html` e o `motor_liquidacao.js` para a pasta local. Nunca editar essa cópia local: ela é sobrescrita na próxima execução.

## Como alterar a calculadora (qualquer conversa)
1. Clonar este repositório (ou `git pull` se já houver clone).
2. Editar o `index.html` daqui (página única: HTML + JS; os modelos de Word e Excel ficam embutidos em base64 nas constantes `TPL_DOCX` e `TPL_XLSX`).
3. Testar no navegador (Playwright/Chromium): calcular o exemplo, gerar o Word e o Excel no modelo e conferir que não sobra `@@CAMPO@@` e que os totais de referência não mudaram.
4. `git commit` e `git push` na `main` (publicação direta autorizada pelo usuário). Avisar o usuário do que mudou.
5. Não é preciso enviar arquivo ao usuário nem ajustar o GP.

## O que NÃO vai por aqui
- `indices.json`: atualizado e enviado pelo programa semanal do usuário (fontes oficiais: PJe-Calc/TRT3, Banco Central, SICOM). Não editar à mão.
- Dados de casos reais (nomes, CPF, processos, caminhos de pastas): nunca neste repositório, que é público. O exemplo da página é fictício.

## Textos do parecer
- O texto do parecer em Word segue o modelo revisado pelo usuário em 19/11/2026. Não citar a sentença como fundamento: o texto diz que os cálculos foram feitos conforme o Manual de Cálculos da Justiça Federal (muitas vezes a sentença não é enviada ao perito).
- O usuário pode editar as frases fixas no quadro "Textos padrão" da página (ficam no navegador dele); a mudança definitiva do modelo para todos é feita aqui.
