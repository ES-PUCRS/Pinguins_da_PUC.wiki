[BranchLayout]: https://github.com/ES-PUCRS/Pinguins_da_PUC/blob/documentation/img/docs/GitLayout.png#  "Branch Layout"
# Branch Layout

O projeto foi separado em três (3) principais branchs, sendo elas master, developer, hotfix.  

## Principais branchs e suas funções
1. master - Utilizada como raiz do projeto, sendo a responsável pelo CI/CD do projeto (Release);
2. hotfix - É utilizada quando houver necessidade de uma correção rápida de um problema em produção;
3. developer - Raiz de todo desenvolvimento e adesão de funcionalidades do projeto.

## Importante
* Para a master é necessário que dois administradores revisem o código antes do merge.
* Para a developer ou hotfix, é necessário a revisão de pelo menos um administrador antes do merge.

## Flow das branchs
Deve-se criar as **branchs de funcionalidades** a partir da **developer**, qual no seu fim terá merge com a developer novamente.  
O merge para a **master** apenas deve ser feito se não tiver erros. Sendo considerada a versão final do projeto.  
![Git Branch Layout][BranchLayout]