# Checklist antes de publicar um site

Um checklist de 10 pontos para conferir antes de colocar qualquer site no ar, principalmente os feitos com IA.

O checklist está em [`checklist-antes-de-publicar-site.md`](checklist-antes-de-publicar-site.md).

## Para que serve

Criar site com IA ficou muito fácil, e muita gente publica sem o mínimo de validação. Este arquivo reúne, em formato de lista com caixinhas, o que costuma ficar para trás: do que o visitante vê (página 404, SEO, celular) ao que ele nunca vê e que causa o maior estrago (chaves de API, validação no backend, permissões).

Baseado na thread de [Otto Ferreira (@ottomktdigital)](https://x.com/ottomktdigital/status/2133224931400024325), publicada em 16/12/2026.

## O que tem nele

| # | Item | Resumo |
|---|------|--------|
| 1 | Página 404 | Personalizada, com a identidade visual e caminho de volta para a home |
| 2 | Metadados e SEO | title, meta description, Open Graph, favicon, URL canônica, Twitter Cards |
| 3 | Celular de verdade | Botões, menus, formulários, teclado virtual, rolagem, 4G, Safari e Chrome |
| 4 | sitemap.xml e robots.txt | Para o Google achar as páginas e saber o que pode rastrear |
| 5 | Analytics e LGPD | Analytics, eventos de conversão, política de privacidade, cookies |
| 6 | Performance | PageSpeed no desktop e no celular, imagens pesadas, Core Web Vitals |
| 7 | Chaves de API | Segredos só no backend; tudo que chega ao navegador pode ser inspecionado |
| 8 | Validação no backend | Formato, obrigatórios, limites, valores permitidos, permissão |
| 9 | Rate limiting | Login, redefinição de senha, formulário, API |
| 10 | Permissões de acesso | Um usuário logado não pode ver dados de outro |

## Como usar

1. Abra o arquivo e vá marcando as caixinhas `[ ]` conforme confere cada ponto no seu site.
2. Comece pelos itens 7 a 10 se o projeto tiver backend: são os que mais pedem atenção em projeto feito com IA.
3. Só publique quando todos os itens aplicáveis estiverem marcados.

Para o Claude fazer essa conferência lendo o seu projeto, use o prompt do repositório `claude-checklist-publicar-site` ou a skill `/checklist-publicar-site`.

## O que ele não faz

- Não é uma auditoria de segurança completa: cobre o básico que mais falha.
- Não testa o site por você: é uma lista de conferência, e cada item precisa ser verificado.
- Em site estático sem backend, os itens 7 a 10 podem não se aplicar.
# Checklist antes de publicar um site

Um checklist de 10 pontos para conferir antes de colocar qualquer site no ar, principalmente os feitos com IA.

O checklist está em [`checklist-antes-de-publicar-site.md`](checklist-antes-de-publicar-site.md).

## Para que serve

Criar site com IA ficou muito fácil, e muita gente publica sem o mínimo de validação. Este arquivo reúne, em formato de lista com caixinhas, o que costuma ficar para trás: do que o visitante vê (página 404, SEO, celular) ao que ele nunca vê e que causa o maior estrago (chaves de API, validação no backend, permissões).

Baseado na thread de [Otto Ferreira (@ottomktdigital)](https://x.com/ottomktdigital/status/2133224931400024325), publicada em 16/12/2026.

## O que tem nele

| # | Item | Resumo |
|---|------|--------|
| 1 | Página 404 | Personalizada, com a identidade visual e caminho de volta para a home |
| 2 | Metadados e SEO | title, meta description, Open Graph, favicon, URL canônica, Twitter Cards |
| 3 | Celular de verdade | Botões, menus, formulários, teclado virtual, rolagem, 4G, Safari e Chrome |
| 4 | sitemap.xml e robots.txt | Para o Google achar as páginas e saber o que pode rastrear |
| 5 | Analytics e LGPD | Analytics, eventos de conversão, política de privacidade, cookies |
| 6 | Performance | PageSpeed no desktop e no celular, imagens pesadas, Core Web Vitals |
| 7 | Chaves de API | Segredos só no backend; tudo que chega ao navegador pode ser inspecionado |
| 8 | Validação no backend | Formato, obrigatórios, limites, valores permitidos, permissão |
| 9 | Rate limiting | Login, redefinição de senha, formulário, API |
| 10 | Permissões de acesso | Um usuário logado não pode ver dados de outro |

## Como usar

1. Abra o arquivo e vá marcando as caixinhas `[ ]` conforme confere cada ponto no seu site.
2. Comece pelos itens 7 a 10 se o projeto tiver backend: são os que mais pedem atenção em projeto feito com IA.
3. Só publique quando todos os itens aplicáveis estiverem marcados.

Para o Claude fazer essa conferência lendo o seu projeto, use o prompt do repositório `claude-checklist-publicar-site` ou a skill `/checklist-publicar-site`.

## O que ele não faz

- Não é uma auditoria de segurança completa: cobre o básico que mais falha.
- Não testa o site por você: é uma lista de conferência, e cada item precisa ser verificado.
- Em site estático sem backend, os itens 7 a 10 podem não se aplicar.
