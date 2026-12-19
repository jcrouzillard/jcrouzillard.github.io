---
nome: Ajuri
ordem: 6
slogan: Eu vim ajudar.
resumo: O barco mais novo, ainda saindo do estaleiro. Um app de Mac e Windows para líderes que não são técnicos montarem equipes de ajudantes de IA só conversando, usando a assinatura de IA que já pagam.
categoria: Agentes de IA · App de Mac e Windows
cor: '#f59e6b'
mascote: ../../assets/projects/ajuri/mascote.svg
mascoteFala: 'Ajuri, em tupi: eu vim ajudar.'
visibilidade: privado
site: https://github.com/BCrewLabs/ajuri-versoes
novo: true
status: Nascendo · versão 0.1.0 para Mac e Windows
desde: out/2026
metricas:
  - { valor: '39', rotulo: 'pull requests desde o primeiro dia' }
  - { valor: '2', rotulo: 'sistemas: Mac e Windows' }
  - { valor: '0', rotulo: 'código para o líder escrever' }
fluxo:
  - { titulo: 'Conversa com o Arandu', detalhe: 'O Início é uma conversa, não um formulário', humano: true }
  - { titulo: 'Uma Oca nasce', detalhe: 'A equipe de ajudantes ganha carta e treino' }
  - { titulo: 'Primeiro resultado', detalhe: 'Algo útil antes mesmo de a Oca ficar pronta' }
  - { titulo: 'Painel do Início', detalhe: 'A saúde de cada equipe num olhar' }
  - { titulo: 'Revisão da semana', detalhe: 'O líder confere e ajusta o rumo', humano: true }
principios:
  - Feito para quem não é técnico. Tudo começa numa conversa.
  - Usa a assinatura de IA que a pessoa já paga, sem conta nova para abrir.
  - As Ocas moram no Google Drive ou no OneDrive da própria pessoa.
  - Critérios invioláveis escritos antes das telas, e protótipo navegável antes do código.
fases:
  - { nome: 'Marca, guia de desenho e protótipo navegável', status: feito }
  - { nome: 'MVP funcionando no Mac, com login do Google e Ocas no Drive', status: feito }
  - { nome: 'Instalador para Windows e botão Atualizar dentro do app', status: feito }
  - { nome: 'Versão 0.1.0 publicada, com página para baixar', status: feito }
  - { nome: 'Todo o poder da IA, propostas, e-mail e chamados no código', status: feito }
  - { nome: 'Provar tudo com IAs, contas e computadores de verdade', status: agora }
stack: [App de Mac (.dmg), Instalador Windows, Google OAuth, Google Drive, Microsoft OneDrive, Claude Code, Codex, GitHub Actions]
galeria: []
---

## O problema

Equipes de agentes de IA ainda são coisa de quem programa. Um líder de time, dono de pequeno negócio ou gestor sabe muito bem o que precisa ser feito, mas não quer abrir terminal, escrever prompt de sistema nem pagar mais uma assinatura para ter ajudantes de IA trabalhando por ele.

## A abordagem

O Ajuri leva o que aprendi montando equipes de agentes nos outros barcos para quem nunca escreveu uma linha de código. O líder **conversa com o Arandu**, e dessa conversa nasce uma **Oca**: uma equipe de ajudantes, com sua carta, seu treino e seus moradores. O Início mostra a saúde de cada equipe, e toda semana há uma revisão para o líder ajustar o rumo.

Cada morador da Oca só entra no trabalho quando o pedido tem a ver com ele, e a resposta diz quem fez o quê. O resultado chega como arquivo, com uma página bonita pronta para virar PDF.

O nome vem do tupi, *"eu vim ajudar"*, e o vocabulário do app segue a mesma raiz.

## Decisões de engenharia

- **App de Mac (.dmg) e instalador de Windows**, para instalar como qualquer outro programa. No Windows, o instalador faz tudo sozinho, sem pedir administrador.
- **Botão Atualizar dentro do app**: ele procura versão nova sozinho, baixa, troca e reabre, sem tocar nas Ocas. Cada versão sai com um botão no GitHub Actions, que monta o "o que mudou" a partir dos PRs.
- **Funciona com Claude Code ou Codex**, a IA que a pessoa já paga, rodando no computador dela. Se a conta da IA sai, o app leva a pessoa para entrar de novo sem abrir o Terminal.
- **Entrar com a conta que a pessoa já usa**, Google ou Microsoft, e as Ocas ficam guardadas no Drive ou no OneDrive dela. Na primeira vez, um assistente de três passos resolve conta e IA, sem arquivo de configuração à vista.
- **Desenho antes do código**: guia de desenho, protótipos navegáveis, critérios invioláveis e fichas de cada tela vieram antes do MVP.
- **Desenvolvido por agentes**, como os outros barcos: cada mudança entra por pull request.

## Para onde vai

O Ajuri quer usar **todo o poder** da IA que a pessoa já paga: criar imagens, PDF, Word e Excel de verdade, pesquisar na web, ler e-mail e sistemas de chamados. Também quer propor rotinas para o que se repete, com um morador responsável, e trazer ideias de melhoria pela Tainá, a moradora das ideias. Essas quatro fases já estão no código, testadas com uma IA e contas de teste. Agora falta provar cada uma com o Claude, o Codex e as contas de verdade.

A regra não muda: a equipe faz sozinha o que é seguro e pergunta antes de enviar, apagar, publicar ou pagar.
