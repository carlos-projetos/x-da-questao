# Metodologia, testes e revisão — X da Questão

## Metodologia

- Jogo educativo de tabuada em arquivo HTML único (`index.html`), publicado via GitHub Pages (`main` / raiz); o arquivo original `codigo-x-da-questao.txt` permanece no repositório como registro do código enviado.
- Progressão por fases (50 fases anunciadas na tela inicial), com código para continuar, área do professor e controles de som e tamanho da letra.
- Prática de multiplicação com retorno imediato ao jogador; uso em sala ou em casa com acompanhamento quando necessário.

## Testes realizados (mesa de revisão — 26/12/2026)

| Item | Resultado |
|---|---|
| Upload do `index.html` | OK |
| GitHub Pages habilitado (`main` / raiz) | OK |
| Abertura de https://carlos-projetos.github.io/x-da-questao/ | OK; tela inicial carregou com título, campo do nome, botões de início/código/professor e controles de som/letra |
| Leitura em tela estreita | OK na revisão visual; elementos principais visíveis |

## Usabilidade

- Entrada simples (nome opcional), botões grandes e controles de som/letra.
- Código para continuar ajuda a retomar o progresso entre sessões/aparelhos.
- A acompanhar com usuários reais: compreensão das regras pelas crianças e uso do código de continuação.

## Confiabilidade e limites

- Sem servidor próprio: disponibilidade depende do GitHub Pages e da conexão.
- Progresso/código devem ser guardados pelo usuário; não usar dados pessoais sensíveis no campo de nome.
- Conteúdo educativo sem garantia de resultado de aprendizagem; revisar respostas e fases ao publicar novas versões.

## Correções feitas nesta revisão

- Versão HTML executável publicada (antes havia apenas o `.txt`).
- GitHub Pages habilitado e testado.
- README atualizado com demonstração e metodologia.
- Esta documentação criada.

## Pendências sugeridas

- Teste com alunos/professores e registro de erros por fase.
- Revisão de acessibilidade (contraste, teclado, leitores de tela).
