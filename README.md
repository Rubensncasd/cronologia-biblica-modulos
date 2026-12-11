# Cronologia Bíblica — Módulos de Traduções Livres

Repositório oficial de módulos de tradução do app **Cronologia Bíblica**.
Só entram aqui traduções **livres ou de domínio público**, cada uma com sua
licença e créditos na própria pasta. As traduções protegidas (NAA, NVI, KJA,
BJ) **não** são distribuídas aqui: elas pertencem às suas editoras e só podem
entrar no app por licença escrita ou por importação do arquivo do próprio
usuário.

## Traduções disponíveis

| Pasta | Tradução | Licença | Livros | Versículos |
|---|---|---|---|---|
| `traducoes/alm1911` | Almeida 1911 | Domínio Público | 66 | 31.101 |
| `traducoes/blivre` | Bíblia Livre (BLIVRE) | CC BY 3.0 BR | 66 | 31.101 |

## Formato do módulo

- `metadata.json` — id, nome, licença, créditos e contagens da tradução.
- Um arquivo JSON por livro: `{name, abbrev, chapters: [{number, verses: [{number, text}]}]}`.
- `LICENSE.md` — a licença integral da tradução.

O app baixa o pacote da tradução (aba Módulos), confere o `metadata.json`,
instala os livros e gera o índice de busca/concordância no aparelho. Todas as
abas do app (Cronologia, Personagens, Atlas, Profecia etc.) se ligam à
tradução pela referência (livro, capítulo, versículo), então qualquer tradução
instalada funciona em todas elas.

## Créditos

- **Almeida 1911** — tradução de João Ferreira de Almeida (edição de 1911), domínio público.
- **Bíblia Livre (BLIVRE)** — Copyright © 2018 Diego Santos, Mario Sérgio e Marco Teles.
  Licença Creative Commons Atribuição 3.0 Brasil (CC BY 3.0).
- Arquivos-fonte obtidos do projeto [biblia.publica](https://github.com/Projeto-Euaggelion/biblia.publica).
- O Cronologia Bíblica é um projeto de Rubens Design.
