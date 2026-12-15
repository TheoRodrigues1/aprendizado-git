# Boas práticas de uso do Git e GitHub

Este documento reúne algumas boas práticas recomendadas para o uso do Git e do GitHub no dia a dia de desenvolvimento.

1. **Escreva mensagens de commit claras e descritivas**: cada commit deve explicar o "o quê" e o "porquê" da mudança, facilitando o entendimento do histórico por outras pessoas (e por você mesmo no futuro).
2. **Faça commits pequenos e frequentes**: dividir o trabalho em commits pequenos e atômicos torna mais fácil revisar, reverter ou identificar a origem de um problema.
3. **Utilize branches para novas funcionalidades**: nunca trabalhe diretamente na branch `main`; crie uma branch específica (ex: `feature/nome-da-funcionalidade`) para cada mudança, mantendo a branch principal sempre estável.
4. **Abra Pull Requests para revisão de código**: use Pull Requests para integrar mudanças à `main`, permitindo revisão, discussão e aprovação antes da mesclagem.
5. **Mantenha o repositório atualizado**: faça `git pull` com frequência para sincronizar seu repositório local com o remoto e evitar conflitos desnecessários.
