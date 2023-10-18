
## Gerenciar a Plataforma OpenShift Container

- **Console Web**: Use a [console web do OpenShift](https://www.example.com) para gerenciar e configurar um cluster OpenShift.

- **Interface de Linha de Comando**: Implante e utilize a CLI do OpenShift com comandos como:
  - `oc login`: Faça login no cluster OpenShift.
  - `oc cluster-info`: Obtenha informações sobre o cluster.

## Criar e Excluir Projetos

- Crie um novo projeto com `oc new-project NOME-DO-PROJETO`.

- Trabalhe com rótulos e seletores para organizar recursos usando `oc label`.

## Localizar e Examinar Imagens de Contêiner

- Encontre e examine imagens de contêineres com `oc get images`.

## Consultar, Formatar e Filtrar Atributos de Recursos do Kubernetes

- Use `oc get`, `oc describe` e `oc describe` para consultar, formatar e filtrar recursos do Kubernetes.

## Importar, Exportar e Configurar Recursos do Kubernetes

- Importe e exporte recursos usando `oc import` e `oc export`.

## Examinar Recursos e o Status do Cluster

- Obtenha informações sobre recursos e o status do cluster usando `oc get` e `oc status`.

## Monitorar Eventos e Alertas do Cluster

- Monitore eventos do cluster com `oc get events`.

## Visualizar Logs

- Visualize logs de contêineres usando `oc logs`.

## Avaliar a Saúde de um Cluster OpenShift

- Use `oc adm top` para avaliar a saúde do cluster.

## Solucionar Problemas Comuns de Contêineres, Pods e Eventos de Cluster

- Solucione problemas com `oc describe` e `oc logs`.

## Utilizar a Documentação do Produto

- Consulte a [documentação do produto OpenShift](https://docs.openshift.com/) para obter informações detalhadas.

## Implantar Aplicativos

- Implane aplicativos a partir de imagens e modelos usando `oc new-app`.

## Implantar Jobs para Executar Tarefas Pontuais

- Crie e execute jobs com `oc create job`.

## Gerenciar Implantações de Aplicativos

- Gerencie implantações usando `oc rollout`.

## Trabalhar com Conjuntos de Réplicas

- Trabalhe com conjuntos de réplicas usando `oc get replicasets`.

## Trabalhar com Rótulos e Seletores

- Use rótulos e seletores para a organização de recursos.

## Configurar Serviços

- Configure serviços para expor aplicativos ao acesso externo usando `oc expose`.

## Gerenciar Armazenamento para Configuração e Dados de Aplicativos

- Crie e gerencie armazenamento usando `oc create storage`.

## Criar e Utilizar Segredos

- Gerencie segredos com `oc create secret`.

## Criar e Utilizar Mapas de Configuração

- Crie e gerencie mapas de configuração usando `oc create configmap`.

## Provisionar Volumes de Armazenamento Persistente para Dados em Blocos e Baseados em Arquivos

- Provisione volumes de armazenamento com `oc create -f`.

## Utilizar Classes de Armazenamento

- Configure classes de armazenamento usando `oc create storageclass`.

## Gerenciar Armazenamento Não Compartilhado com Conjuntos de Estados

- Gerencie armazenamento não compartilhado com conjuntos de estados.

## Configurar Aplicativos para Confiabilidade

- Configure aplicativos para confiabilidade usando `oc set probe`.

## Configurar e Utilizar Sondas de Saúde

- Use sondas de saúde com `oc set probe`.

## Reservar e Limitar a Capacidade de Cálculo de Aplicativos

- Reserve e limite a capacidade de cálculo usando `oc set resources`.

## Escalar Aplicativos para Atender à Demanda Crescente

- Escale aplicativos com `oc scale`.

## Gerenciar Atualizações de Aplicativos

- Atualize aplicativos com `oc rollout`.

## Identificar Imagens Usando Tags e Digests

- Liste imagens e suas tags e hashes de conteúdo com `oc get is`.

## Reverter Implantações Falhadas

- Reverta implantações usando `oc rollout undo`.

## Gerenciar Fluxos de Imagens

- Gerencie fluxos de imagens com `oc get is`.

## Utilizar Gatilhos para Gerenciar Imagens

- Use gatilhos para gerenciar imagens no OpenShift.