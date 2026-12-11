[中文](README.md) · [English](README.en.md)

⚠ Esta tradução reflete em parte uma versão anterior. Estado atual: v1.2, em desenvolvimento ativo — consulte o README em chinês simplificado.


<p align="center">
  <img src="logo-full.png" alt="AI Dispatch Desk" width="640">
</p>

# AI Dispatch Desk

**Transforme um grupo de IAs na sua equipe.**

O AI Dispatch Desk é um "integrador de bancadas de trabalho": reúne os grandes modelos de vários fornecedores num único espaço, onde você distribui tarefas, define as regras, confere o livro de registros e revisa os resumos — como quem lidera uma equipe. Você só diz qual resultado quer; a distribuição, a coordenação, os revezamentos e a aceitação ficam por conta da mesa.

- **Neutro**: não está preso a nenhum fornecedor de modelos — use quem for mais forte, ou quem for mais barato
- **Sem esforço**: um único ponto de entrada para todos os modelos, sem alternar entre vários produtos
- **Seus dados não saem da sua máquina**: todos os dados ficam armazenados apenas localmente, nunca na nuvem

## Como abrir

Este repositório publica um **front-end de arquivo único**: baixe o [`index.html`](index.html) e abra-o diretamente no navegador.

- Sem cadastro, sem ativação, sem nuvem
- Não precisa de instalação, nem de build, nem de servidor
- Todos os dados ficam no armazenamento local do navegador (localStorage / IndexedDB), e os arquivos podem ser exportados e importados

## Funcionalidades implementadas (edição de demonstração)

- **Espaços e membros**: vários espaços totalmente independentes; membros e administradores configurados por espaço; cada membro tem nome de conta, função e estado de atividade
- **Três modos de distribuição**: paralelo, revezamento e arena da mesma tarefa; distribua com Enter; os cartões de tarefa mostram progresso, nova tentativa após falha e interrupção
- **Regras de coordenação**: atribuição + confirmação, prioridade pela taxa de acerto, disjuntor de discussão, trava de reivindicação, e a decisão do administrador é final; as regras podem ser ligadas, desligadas e acrescentadas
- **Troca automática por cota**: quando um membro bate num limite de cota ou de velocidade no meio de uma tarefa, o trabalho passa automaticamente para o próximo membro da cadeia de reserva, levando a tarefa original e a parte já concluída
- **Livro de registros e logs**: cada chamada é lançada no livro; logs de chamadas e fichas de desempenho dos membros podem ser consultados
- **Memória e regras**: uma camada de memória compartilhada sincronizada com todos os membros; um panorama das regras, mais as linhas de base da mesa (relatar falhas com honestidade, aprovação prévia para ações sensíveis, dados apenas locais)
- **Habilidades e conectores**: um catálogo de habilidades com busca, categorias, instalação e desativação; um catálogo de conectores para gerenciar conexões com serviços externos
- **Centro de informações** (a camada de busca da barra superior): rankings de modelos (cinco tabelas + um gráfico de tendências multilinha), novidades dos fornecedores, ofertas oficiais, sugestões de habilidades, sugestões de regras e recomendações de conectores
- **Faixa de informações ao vivo**: uma faixa rolante na barra de subtítulo, com o modelo que você escolher (ações acompanhadas / notícias ao vivo / desligada)
- **Página visual**: um mapa estelar dos membros e uma linha de dados em tempo real
- **Funções de apoio**: central de pendências, caixa de sugestões, modelos de tarefa, painel de pré-visualização à direita, recomendação e vínculo de PC na nuvem, e alertas sonoros para quatro tipos de eventos
- **Assistente de primeira execução**: conecte seu primeiro modelo → teste de conexão → recomendações de primeira execução → escolha um administrador → crie seu primeiro espaço; além de um modo de visita totalmente sinalizado

## Sobre a demonstração (leia primeiro)

Este repositório é uma **edição de demonstração front-end**, declarada com honestidade:

- As respostas dos modelos, a execução das distribuições, as pontuações dos rankings, as ofertas, as cotações, os estados de conexão e afins são **dados de demonstração**, marcados como "demo" em toda a interface
- Ainda não está conectado de verdade à API de nenhum fornecedor; a forma de conexão planejada é a "incorporação" — a mesa atua como hospedeira e lança a CLI oficial ou a versão web de cada fornecedor, usando a conta do próprio cliente; a plataforma não intermedia o tráfego nem guarda chaves na nuvem
- A opção "Verificar atualizações" nas configurações é uma verificação de demonstração e não está ligada a nenhuma fonte real de atualizações

A fronteira entre funcionalidades definitivas e comportamento de demonstração é a sinalizada na interface; este README não apresenta como implementadas capacidades que não estão.

## Notas técnicas

- Um único arquivo HTML com todo o CSS e o JavaScript, zero dependências, zero build
- Interface escura; a linguagem de design é "Whispering Radiance": a luz acompanha o mouse, a seleção aparece apenas pelo clareamento, sem molduras nem blocos de cor
- A edição para desktop prevê empacotar o mesmo HTML com Electron para Windows / macOS

## Logo

<p>
  <img src="logo-icon.png" alt="Logo do AI Dispatch Desk" width="160">
</p>

Um logotipo de um só traço: uma linha entra horizontalmente pela esquerda, dá uma volta completa no círculo e sai pela direita — despachar é fazer todas as capacidades fluírem por uma única linha.

---

O AI Dispatch Desk continua em desenvolvimento, e este repositório é atualizado a cada versão.
