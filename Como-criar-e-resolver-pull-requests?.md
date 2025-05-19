Primeiramente vamos Criar uma Pull requests:
Crie uma nova branch com o comando: 
**git checkout -b minha-branch;**
Agora faça as alterações desejadas;
Adicione e faça a commit das mudanças com: 
**git add .**
**git commit -m "Adiciona nova funcionalidade"**
Envie  sua branch para o repositório remoto:
**git push origin minha-branch**
Crie o Pull Request na interface web
Vá até o repositório no GitHub/GitLab.
Clique em "Compare & pull request" ou "New merge request".
Adicione um título descritivo e uma descrição clara.
Selecione a branch de base (ex: main) e a branch de comparação (ex: minha-feature).
(Opcional) Marque revisores ou responsáveis.

Como resolver um Pull request:
Solicitar alterações ou aprovar
Clique em "Request changes" se algo precisa ser modificado.
Ou em "Approve" se está tudo certo.
Se existir conflitos resolva com:
**Se o PR tiver conflitos com a branch base:**
**git checkout minha-feature**
**git pull origin main**
**# Resolva os conflitos nos arquivos**
**git add .**
**git commit -m "Resolve conflitos com main"**
**git push origin minha-feature**
azer o merge
Se aprovado, clique em "Merge pull request" (GitHub) ou "Merge" (GitLab). Escolha a estratégia de merge:
**Merge commit**: histórico completo
**Squash and merge**: condensa os commits
**Rebase and merge**: histórico linear
Depois do Merge
Apague a branch remota (opcional, mas boa prática) com:
**git push origin --delete minha-feature**
Apague a branch local com:
**git branch -d minha-feature**