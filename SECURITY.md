# Segurança | Kadron Tech

## Comunicação de vulnerabilidades

Comunique problemas de segurança de forma privada ao responsável pelo projeto. Não publique credenciais, dados pessoais ou detalhes exploráveis em issues públicas.

## Checklist de revisão

- Revisar dependências com `npm audit` e validar `npm run lint` e `npm run build` antes do merge.
- Manter credenciais fora do código e de variáveis `NEXT_PUBLIC_*`.
- Conferir formulários, cabeçalhos de segurança e configurações de preview antes de publicar.

## Publicação

As mudanças devem passar por revisão e testes em ambiente isolado antes de integrar à branch `main`. Não usar dados ou segredos de produção em ambientes de preview. Este documento não certifica a segurança do sistema.
