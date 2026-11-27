# Descomplicando Soft Skills

Microsite da **Flow Foco Consultoria** sobre desenvolvimento de competências comportamentais para profissionais de tecnologia, operações e liderança.

**Produção:** https://softskills.flowfoco.com.br

## Proposta

A página conduz o visitante por três movimentos:

1. **O que são:** amplia a noção de soft skills para além das habilidades sociais, com seis agrupamentos didáticos (pensar, resolver, organizar, decidir, conectar, adaptar).
2. **Como funciona uma competência:** apresenta o modelo **CHAVE** (Conhecimento, Habilidades, Atitude, Valores e Experiência) como um sistema interdependente, e não como uma soma de atributos.
3. **Como desenvolver:** oferece 12 desafios de desenvolvimento estruturados em *desafio*, *aplicação*, *reflexão* e *evidências*.

O princípio metodológico que orienta a experiência: realizar uma atividade não equivale a desenvolver uma competência. A evolução é inferida a partir de evidências de mudança comportamental ao longo do tempo. Por isso o site não usa pontuação, gamificação nem percentuais de progresso.

## Arquitetura

Site estático em arquivo único, sem build, sem framework e sem dependências de runtime.

| Arquivo | Função |
|---|---|
| `index.html` | Marcação, estilos e scripts da página |
| `og.png` | Imagem Open Graph (1200×630) |
| `CNAME` | Domínio customizado do GitHub Pages |

**Destaques de implementação**

- **Modelo CHAVE em SVG:** pentágono renderizado e animado com `requestAnimationFrame`. O deslocamento de um vértice se propaga aos demais por distância no ciclo (vizinhos ≈ 45%, opostos ≈ 22%), com defasagem temporal e interpolação *ease-in-out*. O modelo é sincronizado com os controles da seção.
- **Conteúdo orientado a dados:** os desafios vivem em uma única estrutura (`DESAFIOS`), que alimenta o seletor, a renderização e o texto exportado para a área de transferência.
- **Acessibilidade:** controles nativos com `aria-pressed` e `aria-live`, foco visível, navegação por teclado e respeito a `prefers-reduced-motion` (sem autoplay nem transições para quem solicita menos movimento).
- **Responsividade:** layouts em CSS Grid com pontos de quebra em 900 px e 650 px, testados de 375 px a 1280 px.
- **Identidade visual:** tokens em CSS custom properties, seguindo o padrão Flow Foco (fundo `#1E2228`, destaque `#1DD3B0`, Poppins e Anton via Google Fonts).

## Desenvolvimento local

```bash
python -m http.server 8000
# http://localhost:8000
```

Para editar o conteúdo dos desafios, altere o array `DESAFIOS` em `index.html`. Cada item segue o contrato `{ id, nome, desafio, aplicacao, reflexao[], evidencias }`.

## Deploy

Publicação contínua via **GitHub Pages** a partir da branch `main` (raiz do repositório), com domínio customizado definido em `CNAME`. Todo push para `main` publica em produção.

## Licença

© Flow Foco Consultoria. Todos os direitos reservados. Conteúdo e metodologia não podem ser reproduzidos sem autorização.
