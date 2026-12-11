# Kadron Tech | Site institucional

> Soluções tecnológicas, desenvolvimento web e automação.

![Next.js](https://img.shields.io/badge/Next.js-16-111111?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Kadron](https://img.shields.io/badge/Kadron-Tech-C80313)

## Sobre

Repositório do site institucional da Kadron Tech. Centraliza a presença digital da empresa, seus componentes visuais e recursos de mídia.

## Tecnologias

Next.js 16, React 19, TypeScript, Tailwind CSS 4 e ESLint.

## Estrutura

| Caminho | Finalidade |
| --- | --- |
| `src/app/` | Rotas e páginas |
| `src/components/` | Componentes reutilizáveis |
| `public/` | Recursos estáticos públicos |
| `imagens/` e `videoss/` | Acervo de mídia existente |

Os diretórios originais foram preservados para evitar quebra de referências.

## Desenvolvimento local

Com Node.js compatível com Next.js 16 (20.9+), execute:

```bash
npm ci
npm run dev
```

Acesse http://localhost:3000.

```bash
npm run lint
npm run build
npm start
```

Valide o build antes de publicar. Não use dados ou segredos de produção em ambientes de revisão.

## Fluxo de desenvolvimento

- `main`: versão estável; não envie alterações diretamente sem revisão.
- `review/*` ou `feature/*`: desenvolvimento e revisão isolados.
- Antes de integrar, confira o diff, valide o ambiente de testes e a configuração de publicação.

## Segurança

Não versione credenciais, arquivos de ambiente reais ou dados de clientes. Consulte [SECURITY.md](SECURITY.md) para orientações de manutenção.

---

**Kadron Tech · Soluções Tecnológicas**
