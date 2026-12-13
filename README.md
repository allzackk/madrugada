# CRM Internet — GitHub Pages

Versão estática e minimalista do CRM Internet para venda de planos de internet, feita para publicar no GitHub Pages sem servidor e sem dependências externas.

## Como publicar

1. Coloque a pasta `crm-internet` em um repositório do GitHub, ou copie `index.html` para a raiz/`docs` do repositório que será publicado.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch principal e a pasta onde está o `index.html` (`/root` se estiver na raiz, ou `/docs` se estiver em `docs`).
5. Salve e aguarde o GitHub gerar a URL pública do Pages.

Se o CRM ficar em uma subpasta, por exemplo `crm-internet/index.html`, a URL será parecida com:

```text
https://SEU-USUARIO.github.io/SEU-REPOSITORIO/crm-internet/
```

## Primeiro acesso

Se ainda não houver usuários neste navegador, o sistema cria três usuários de teste:

- Admin: usuário `admin`, senha `admin123`
- Backoffice: usuário `backoffice`, senha `backoffice123`
- Vendedor: usuário `vendedor`, senha `vendedor123`

Troque as senhas antes de usar de verdade e não compartilhe as senhas padrão.

Cadastro público sempre cria perfil **vendedor**. Perfis **backoffice** e **admin** só podem ser definidos por um admin na tela de equipe.

## O que funciona nesta versão

- Login e cadastro.
- Perfis admin, backoffice e vendedor.
- Admin cria, edita, ativa e desativa planos e preços.
- Vendedor cadastra leads e lança vendas selecionando um plano existente.
- Preço e comissão da venda são calculados automaticamente a partir do plano.
- Backoffice audita vendas, muda status, define data e período da instalação e anexa gravação da chamada de auditoria.
- Agenda de instalações, painel do mês, funil e ranking de vendedores.
- Senhas guardadas com hash SHA-256 + salt, nunca em texto puro.

## Limitações importantes

Esta é uma versão estática para protótipo e validação rápida:

- Não há servidor nem banco de dados compartilhado.
- Os dados ficam no `localStorage` do navegador de cada pessoa.
- Vendedor, backoffice e admin **não veem os mesmos dados** se usarem navegadores ou aparelhos diferentes.
- Limpar dados do navegador apaga usuários, leads, vendas, planos e histórico salvos localmente.
- A gravação de auditoria pode ser ouvida na sessão em que foi enviada; nesta versão, apenas os metadados do arquivo ficam persistidos. O áudio não é compartilhado entre navegadores.
- GitHub Pages em repositório público deixa o código visível para qualquer pessoa. Não coloque dados reais de clientes, senhas reais, tokens ou gravações reais nesta versão.
- Login em site estático não é segurança real de produção. Para uso comercial, migre para hospedagem com backend, banco de dados, autenticação no servidor, controle de acesso e armazenamento privado de arquivos.

## Próximo passo recomendado

Use esta versão para validar fluxo, telas e regras com a equipe. Se fizer sentido, evolua para uma versão com backend e banco de dados, mantendo a mesma experiência: vendedor lança, backoffice audita e agenda, admin controla planos, usuários e comissão.
