# CLP 1.0 - modelo de layout

O CLP 1.0 é o padrão de navegação dos projetos pessoais que usam o Hub como referência. O componente `Clp` reúne as rotas, a barra lateral e o histórico. Cada página recebe o espaço de conteúdo abaixo do título e do subtítulo da rota.

## Como fica na tela

**Início com a barra lateral aberta** · O nome Hub fica centralizado no cabeçalho, sem linha abaixo. Os cinco destinos ocupam três colunas. A página inicial repete os quatro atalhos de conteúdo.

![Início do Hub com a rota ativa iluminada e os atalhos Chat, Notas, Tarefas e Links](prints/inicio.png)

**Tarefas com a barra recolhida** · A coluna de ícones mantém a seleção em Tarefas enquanto o ponteiro exibe a dica de Chat. A lista usa tarefas de exemplo.

![Barra lateral compacta com tooltip de Chat e três tarefas de exemplo](prints/tarefas.png)

**Início no celular** · Em 390 px, os atalhos ocupam duas colunas. A segunda linha começa com Tarefas, alinhada à esquerda.

<img src="prints/celular.png" width="390" alt="Hub em tela estreita com barra compacta e quatro atalhos em duas linhas">

## Componentes

| Componente | Responsabilidade |
| --- | --- |
| `Clp` (`src/Clp.tsx`) | Define as rotas, resolve o fragmento da URL, controla a barra lateral e renderiza a página ativa. |
| `RouteGrid` (`src/RouteGrid.tsx`) | Organiza os links da barra e os atalhos de Início na ordem das rotas. |
| `RouteButton` (`src/RouteGrid.tsx`) | Combina ícone, nome acessível, estado ativo e tooltip. A dica aparece ao passar o mouse ou focar pelo teclado. Escape fecha a dica. |
| `NavPill` (`src/NavPill.tsx`) | Posiciona o destaque luminoso sobre a rota ativa. Acompanha mudanças de tamanho e respeita a preferência por movimento reduzido. |
| `Pointer` (`src/Pointer.tsx`) | Exibe o cursor circular do Hub em dispositivos compatíveis com ponteiro preciso. |
| `Home` (`src/Clp.tsx`) | Reutiliza a grade com `routes.slice(1)` para oferecer os demais destinos. |
| `Notes` (`src/Notes.tsx`) e `Collection` (`src/Collection.tsx`) | Exemplificam páginas com conteúdo próprio. Notas usa um editor e uma biblioteca. Tarefas e Links compartilham o formulário e a lista. |

O Hub usa React e TypeScript, ícones Lucide, animações Framer Motion e as fontes Anta e Inter. As capturas mostram o Hub original. O chat, os sons e as páginas de conteúdo são recursos do Hub que cada projeto pode adaptar.

## Regras do CLP 1.0

- **Navegação** — Mantenha a lista `routes` e a função `navigate` em `Clp`. Os links usam fragmentos como `#notas`. A primeira rota é a página inicial e serve de destino padrão. O botão Voltar usa o histórico do navegador e fica desabilitado quando falta uma rota anterior registrada pelo CLP.
- **Barra lateral** — Use 300 px aberta e 68 px recolhida. Salve `open` ou `closed` em `localStorage`. O Hub usa `hub:sidebar`. Em um novo projeto, escolha uma chave própria.
- **Telas estreitas** — Até 650 px, a barra começa recolhida na primeira visita. A preferência salva tem prioridade. Ao escolher uma rota com o menu aberto, a barra volta ao modo compacto.
- **Cabeçalho** — Centralize o nome do projeto no cabeçalho da barra, sem separador horizontal. O botão de recolher fica à direita. No conteúdo, alinhe à esquerda o ícone, o título da rota e o subtítulo.
- **Grade** — Preencha da esquerda para a direita e retome na primeira coluna da linha seguinte. Use no mínimo 4 px de padding e 4 px entre botões. A referência usa 4 px de padding e 6 px de intervalo.
- **Botões** — Use tooltip e nome acessível, inclusive quando só o ícone estiver visível. Identifique a rota atual com `aria-current="page"`. Preserve o foco visível.
- **Tipografia** — Use Anta no nome do projeto, nos títulos, subtítulos e nomes das rotas. Use Inter no corpo do texto. O tema do Hub combina fundo preto, texto claro e brilho na seleção.

A grade em `src/RouteGrid.css` usa botões de 88 × 94 px na barra aberta, 42 × 42 px na barra compacta e 132 × 94 px nos atalhos. As alturas são mínimas. Ajuste as cores e fontes em `src/theme.css` e a estrutura em `src/styles.css`.

## Adicionar uma rota no Hub

No projeto de referência, importe o ícone e a página em `src/Clp.tsx`. Acrescente uma entrada a `routes` na posição em que ela deve aparecer.

```tsx
{
  id: 'agenda',
  title: 'Agenda',
  subtitle: 'Consulte os próximos compromissos.',
  icon: CalendarDays,
  page: Agenda,
}
```

Com `CalendarDays` de `lucide-react` e o componente `Agenda` importados, a entrada cria o link `#agenda` na barra e o atalho em Início. Use um `id` único e estável para preservar links diretos.

Para conferir a integração, abra `#agenda`, recolha o menu, recarregue a página e navegue com Tab. Teste Voltar e reduza a janela até os atalhos ocuparem mais de uma linha.
