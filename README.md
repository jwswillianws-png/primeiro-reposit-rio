# Website - Willian Santos

Este repositório contém o site estático de portfólio de Willian Santos.

Objetivo deste README
- Explicar como publicar o site no GitHub Pages.
- Fornecer um checklist curto para deixar o site pronto para venda.

Como publicar no GitHub Pages (passos rápidos - PowerShell)
1) Abra o PowerShell e vá até a pasta do projeto:
```powershell
cd 'C:\Users\Pichau\Desktop\Arquivos Minecraft MPZyn\Nova pasta\Nova pasta'
```

2) Inicializar git, commitar e conectar a um repositório remoto (substitua `<seu-usuario>` e `<nome-do-repo>`):
```powershell
git init
git add .
git commit -m "Initial site commit"
# Crie o repo no GitHub (site) manualmente ou usando o site/gh CLI
# Se você criar o repo no GitHub com o nome <nome-do-repo>, então:
git remote add origin https://github.com/<seu-usuario>/<nome-do-repo>.git
git branch -M main
git push -u origin main
```

3) Habilitar GitHub Pages (via web):
- Vá ao repositório no GitHub > Settings > Pages
- Fonte (Source): selecione `main` branch e `/ (root)`, salve.
- Após alguns minutos o site ficará disponível em `https://<seu-usuario>.github.io/<nome-do-repo>/`.

Alternativa com `gh` (GitHub CLI) para criar o repo e publicar em um passo (se tiver `gh` autenticado):
```powershell
gh repo create <seu-usuario>/<nome-do-repo> --public --source=. --remote=origin --push
# Depois vá em Settings > Pages e habilite (ou use gh api para habilitar automaticamente)
```

Observação sobre domínio personalizado
- Se quiser domínio próprio, adicione `CNAME` na raiz com o domínio e configure o DNS no provedor.

Checklist rápido para vender o site (curto e direto)
- Substituir imagens e textos placeholder por conteúdo real (foto profissional, descrição real).
- Revisar contatos: Whatsapp/e-mail devem funcionar e estar corretos.
- Testar responsividade em mobile e tablet (DevTools).
- Otimizar imagens (compressão) e reduzir peso total da página (<~1-2MB ideal).
- Verificar performance básica (Lighthouse) e corrigir problemas críticos (bloqueio de render, imagens grandes).
- SEO básico: meta title, meta description, tags sociais (Open Graph), URLs amigáveis.
- Licença/termos: definir se o comprador terá direitos e como será transferido.
- Teste final: abrir no Chrome/Edge, checar links e formulários.

Se quiser, eu posso:
- Gerar os comandos exatos a rodar no seu PowerShell e explicar cada passo.
- Ajudar a criar o repositório no GitHub usando `gh` (se você autorizar/possuir o CLI autenticado).
- Publicar automaticamente se você me fornecer instruções para autenticação (não recomendável compartilhar credenciais aqui).

---
Próximo passo sugerido: quer que eu gere os comandos prontos com seu nome de usuário e nome de repositório para copiar/colar no PowerShell?