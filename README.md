# 🐳 Kubernetes & Docker - Guia Rápido de Troubleshooting

Guia prático com comandos essenciais para resolver problemas no dia a dia de DevOps.

---

## 📦 **DOCKER**

### **1. Gerenciamento de Containers**

#### **Listar containers**
```bash
# Listar todos os containers (rodando + parados)
docker ps -a

# Apenas containers rodando
docker ps

# Formato personalizado (ID + Nome)
docker ps --format "table {{.ID}}\t{{.Names}}"

# Últimos 5 containers criados
docker ps -n 5
```

#### **Iniciar/Parar/Remover**
```bash
# Iniciar container
docker start <container_id|nome>

# Parar container
docker stop <container_id|nome>

# Parar todos os containers
docker stop $(docker ps -q)

# Reiniciar container
docker restart <container_id|nome>

# Remover container (parado)
docker rm <container_id|nome>

# Remover todos os containers parados
docker container prune

# Remover container em execução (forçar)
docker rm -f <container_id|nome>

# Remover todos os containers (cuidado!)
docker rm -f $(docker ps -aq)
```

#### **Inspecionar Containers**
```bash
# Detalhes completos do container
docker inspect <container_id|nome>

# Apenas informações específicas (ex: IP)
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_id>

# Estatísticas em tempo real (CPU, memória, rede)
docker stats

# Logs do container
docker logs <container_id|nome>

# Logs em tempo real (follow)
docker logs -f <container_id|nome>

# Últimas 100 linhas
docker logs --tail 100 <container_id|nome>

# Logs com timestamp
docker logs -t <container_id|nome>
```

---

### **2. Gerenciamento de Imagens**

#### **Listar e Buscar Imagens**
```bash
# Listar imagens locais
docker images
docker image ls

# Imagens específicas
docker images <nome_imagem>

# Buscar imagem no Docker Hub
docker search <palavra_chave>

# Baixar imagem
docker pull <imagem:tag>

# Baixar multiple tags
docker pull <imagem>:<tag1> <imagem>:<tag2>
```

#### **Remover Imagens**
```bash
# Remover imagem específica
docker rmi <imagem:tag>

# Remover por ID
docker rmi <image_id>

# Remover imagem não utilizada (dangling)
docker image prune

# Remover todas as imagens não utilizadas
docker image prune -a

# Remover todas as imagens (cuidado!)
docker rmi $(docker images -q)
```

#### **Build e História**
```bash
# Build de imagem
docker build -t <nome:tag> .

# Build com arquivo Dockerfile específico
docker build -f Dockerfile.prod -t <nome:tag> .

# Build sem cache
docker build --no-cache -t <nome:tag> .

# Ver histórico de camadas
docker history <imagem:tag>

# Salvar imagem para arquivo tar
docker save -o imagem.tar <imagem:tag>

# Carregar imagem de arquivo tar
docker load -i imagem.tar

# Taggear imagem existente
docker tag <imagem:tag> <novo_nome:tag>
```

---

### **3. Redes**

#### **Gerenciamento de Redes Docker**
```bash
# Listar redes
docker network ls

# Detalhes da rede
docker network inspect <rede_id|nome>

# Criar rede
docker network create --driver bridge <nome_rede>

# Conectar container à rede
docker network connect <rede> <container>

# Desconectar container da rede
docker network disconnect <rede> <container>

# Remover rede (sem containers conectados)
docker network rm <rede>

# Remover todas as redes não utilizadas
docker network prune
```

#### **Configuração de Rede do Container**
```bash
# IP do container
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>

# Portas mapeadas
docker port <container_id|nome>

# Info de redes
docker network ls
```

---

### **4. Volumes**

#### **Gerenciamento de Volumes**
```bash
# Listar volumes
docker volume ls

# Detalhes do volume
docker volume inspect <volume_nome>

# Criar volume
docker volume create <nome_volume>

# Remover volume
docker volume rm <nome_volume>

# Remover volumes não utilizados
docker volume prune

# Uso de volume por containers
docker ps -a --filter volume=<volume_nome>
```

#### **Mount de Volumes**
```bash
# Rodar container com volume
docker run -v <volume_nome>:<caminho_container> <imagem>

# Com bind mount (diretório hospedeiro)
docker run -v /caminho/hospedeiro:/caminho/container <imagem>

# Volume readonly
docker run -v <volume>:<caminho>:ro <imagem>

# Named volume automaticamente criado
docker run -v nome_volume:/caminho/container <imagem>
```

---

### **5. Logs e Debugging**

#### **Acesso ao Container**
```bash
# Executar comando no container rodando
docker exec <container_id|nome> <comando>

# Exemplo: ver processos
docker exec <container> ps aux

# Acessar shell interativo
docker exec -it <container_id|nome> /bin/bash
docker exec -it <container_id|nome> sh

# Executar como usuário específico
docker exec -u <usuario> <container_id|nome> <comando>

# Executar com variáveis de ambiente
docker exec -e "VAR=valor" <container_id|nome> <comando>
```

#### **Debug Avançado**
```bash
# Ver processos do container de fora
docker top <container_id|nome>

# Eventos do Docker
docker events --filter 'event=die' --filter 'event=start'

# Monitorar uso de recursos
docker stats --no-stream

# Ver diffs (arquivos modificados)
docker diff <container_id|nome>

# Exportar filesystem do container
docker export <container_id> > container_fs.tar

# Importar container de tar
docker import container_fs.tar nome_container:tag
```

---

### **6. Troubleshooting Comum**

#### **Container não inicia**
```bash
# Ver logs
docker logs <container_id>

# Testar imagem localmente
docker run --rm <imagem> <comando_test>

# Verificar portas em uso
netstat -ano | findstr :<porta>

# Verificar recursos (memória, CPU)
docker system df

# Ver detalhes do container
docker inspect <container_id>
```

#### **Problemas de rede**
```bash
# Testar conectividade do container
docker exec <container> ping 8.8.8.8

# Ver DNS
docker exec <container> cat /etc/resolv.conf

# Inspecionar rede
docker network inspect <rede>

# Limpar redes não utilizadas
docker network prune
```

#### **Problemas de volumes**
```bash
# Ver mounts do container
docker inspect <container> | grep -A 10 Mounts

# Verificar se volume existe
docker volume ls | grep <volume>

# Ver path real do volume
docker volume inspect <volume> | grep Mountpoint
```

---

## ☸️ **KUBERNETES**

### **1. Básico - Pods, Services, Deployments**

#### **Pods**
```bash
# Listar pods
kubectl get pods

# Pods em todos namespaces
kubectl get pods --all-namespaces

# Pods com labels personalizados
kubectl get pods -l app=nginx,env=prod

# Pods em namespace específico
kubectl get pods -n <namespace>

# Formato wide (inclui IP, node)
kubectl get pods -o wide

# Com labels
kubectl get pods --show-labels

# Watch em tempo real
kubectl get pods -w

# Descrição detalhada do pod
kubectl describe pod <pod_nome>

# Logs do pod
kubectl logs <pod_nome>

# Logs em tempo real
kubectl logs -f <pod_nome>

# Logs de container específico (se múltiplos)
kubectl logs <pod_nome> -c <container_nome>

# Últimas 50 linhas
kubectl logs --tail=50 <pod_nome>

# Excluir pod
kubectl delete pod <pod_nome>

# Forçar exclusão imediata
kubectl delete pod <pod_nome> --grace-period=0 --force
```

#### **Deployments**
```bash
# Listar deployments
kubectl get deployments
kubectl get deploy

# Descrição do deployment
kubectl describe deployment <deploy_nome>

# Escalar deployment
kubectl scale deployment <deploy_nome> --replicas=3

# Atualizar imagem
kubectl set image deployment/<deploy_nome> <container_nome>=<nova_imagem:tag>

# rollout status (ver progresso)
kubectl rollout status deployment/<deploy_nome>

# Rollback para versão anterior
kubectl rollout undo deployment/<deploy_nome>

# Rollback para revisão específica
kubectl rollout undo deployment/<deploy_nome> --to-revision=2

# Histórico de rollout
kubectl rollout history deployment/<deploy_nome>

# Pausar rollout
kubectl rollout pause deployment/<deploy_nome>

# Retomar rollout
kubectl rollout resume deployment/<deploy_nome>
```

#### **Services**
```bash
# Listar services
kubectl get services
kubectl get svc

# Descrição do service
kubectl describe service <service_nome>

# Expor deployment como service
kubectl expose deployment <deploy_nome> --port=80 --target-port=8080

# Service tipo NodePort
kubectl expose deployment <deploy_nome> --type=NodePort --port=80

# Service tipo LoadBalancer
kubectl expose deployment <deploy_nome> --type=LoadBalancer --port=80

# Excluir service
kubectl delete service <service_nome>
```

---

### **2. Namespaces**

```bash
# Listar namespaces
kubectl get namespaces
kubectl get ns

# Criar namespace
kubectl create namespace <nome>

# Deletar namespace
kubectl delete namespace <nome>

# Usar namespace específico (contexto)
kubectl config set-context --current --namespace=<nome>

# Recursos em namespace específico
kubectl get all -n <namespace>

# Espaço de nomes atual
kubectl config view --minify | grep namespace
```

---

### **3. ConfigMaps & Secrets**

#### **ConfigMaps**
```bash
# Listar configmaps
kubectl get configmaps

# Criar configmap
kubectl create configmap <nome> --from-literal=key=value

# De arquivo
kubectl create configmap <nome> --from-file=arquivo.properties

# Ver configmap
kubectl get configmap <nome> -o yaml

# Descrever configmap
kubectl describe configmap <nome>
```

#### **Secrets**
```bash
# Listar secrets
kubectl get secrets

# Criar secret genérico
kubectl create secret generic <nome> --from-literal=username=admin --from-literal=password='senha123'

# Secret de arquivo
kubectl create secret generic <nome> --from-file=ssh-privatekey=~/.ssh/id_rsa

# Secret tipo docker-registry
kubectl create secret docker-registry <nome> \
  --docker-server=<registry> \
  --docker-username=<user> \
  --docker-password=<pass> \
  --docker-email=<email>

# Decodificar secret (base64)
kubectl get secret <nome> -o jsonpath="{.data.chave}" | base64 --decode
```

---

### **4. Debug & Troubleshooting**

#### **Diagnóstico de Pods**
```bash
# Pods com problemas
kubectl get pods --field-selector=status.phase=Failed

# Pods não rodando
kubectl get pods --field-selector=status.phase!=Running

# Eventos recentes (importante!)
kubectl get events --sort-by='.lastTimestamp'

# Eventos de namespace específico
kubectl get events -n <namespace>

# Eventos de pod específico
kubectl get events --field-selector involvedObject.kind=Pod,involvedObject.name=<pod_nome>

# Descrever todos os pods (debug批量)
kubectl describe pods

# Descrever all resources
kubectl describe all
```

#### **Acesso e Logs**
```bash
# Logs de todos os containers de um pod
kubectl logs <pod_nome> --all-containers=true

# Logs anteriores (após restart)
kubectl logs <pod_nome> --previous

# Logs com timestamp
kubectl logs <pod_nome> --timestamps

# Acessar shell (se container rodando)
kubectl exec -it <pod_nome> -- /bin/bash

# Executar comando no pod
kubectl exec <pod_nome> -- <comando>

# Executar em namespace específico
kubectl exec -n <namespace> <pod_nome> -- <comando>

# Port forward (acesso local)
kubectl port-forward pod/<pod_nome> <porta_local>:<porta_pod>
kubectl port-forward svc/<service_nome> <porta_local>:<porta_service>
```

#### **Nodes**
```bash
# Status dos nodes
kubectl get nodes

# Informações detalhadas do node
kubectl describe node <node_nome>

# Uso de recursos por node
kubectl top nodes

# Pods por node
kubectl get pods -o wide --all-namespaces | grep <node_nome>

# Cordon (bloquear agendamento)
kubectl cordon <node_nome>

# Uncordon (permitir agendamento)
kubectl uncordon <node_nome>

# Drain (esvaziar node - cuidado!)
kubectl drain <node_nome> --ignore-daemonsets

# Taints do node
kubectl describe node <node_nome> | grep Taint
```

---

### **5. Resources & Limits**

```bash
# Ver uso de recursos
kubectl top pods
kubectl top pods -n <namespace>

# Uso por node
kubectl top nodes

# Recursos definidos
kubectl get pods -o json | jq '.items[].spec.containers[].resources'

# Horizontal Pod Autoscaler
kubectl get hpa

# Criar HPA
kubectl autoscale deployment <deploy_nome> --cpu-percent=50 --min=2 --max=10
```

---

### **6. Context & Config**

```bash
# Contextos atuais
kubectl config current-context

# Listar todos contextos
kubectl config get-contexts

# Trocar contexto
kubectl config use-context <contexto>

# Ver cluster atual
kubectl config view

# Namespace atual
kubectl config view --minify | grep namespace

# Listar clusters
kubectl config get-clusters

# Usuários
kubectl config get-users
```

---

### **7. Troubleshooting Comum**

#### **Pod em CrashLoopBackOff**
```bash
# 1. Ver logs (incluindo anteriores)
kubectl logs <pod_nome> --previous

# 2. Descrever pod (eventos importantes)
kubectl describe pod <pod_nome>

# 3. Ver imagem usada
kubectl get pod <pod_nome> -o jsonpath='{.spec.containers[0].image}'

# 4. Testar comando manualmente
kubectl exec <pod_nome> -- <comando_problema>

# 5. Ver resources (OOMKilled?)
kubectl describe node | grep -A 5 "Allocated resources"

# 6. Remover pod (deployment recria)
kubectl delete pod <pod_nome>
```

#### **Pod Pending (não agenda)**
```bash
# 1. Ver eventos
kubectl get events --sort-by='.lastTimestamp'

# 2. Ver reasons no describe
kubectl describe pod <pod_nome>

# 3. Verificar recursos no node
kubectl top nodes
kubectl describe node <node_nome>

# 4. Verificar tolerations/affinities
kubectl get pod <pod_nome> -o yaml | grep -A 5 -B 5 "affinity\|tolerations"

# 5. Verificar node selectors
kubectl get pod <pod_nome> -o jsonpath='{.spec.nodeSelector}'

# 6. Verificar taints nos nodes
kubectl describe nodes | grep -i taint
```

#### **Pod ImagePullBackOff**
```bash
# 1. Verificar nome da imagem
kubectl get pod <pod_nome> -o jsonpath='{.spec.containers[0].image}'

# 2. Verificar registry secrets
kubectl get pod <pod_nome> -o jsonpath='{.spec.imagePullSecrets}'

# 3. Testar pull manual
docker pull <imagem>

# 4. Verificar imagePullPolicy
kubectl get pod <pod_nome> -o jsonpath='{.spec.containers[0].imagePullPolicy}'

# 5. Criar secret se necessário
kubectl create secret docker-registry regcred \
  --docker-server=<registry> \
  --docker-username=<user> \
  --docker-password=<pass>
```

#### **Erro de rede/Connectivity**
```bash
# 1. Verificar endpoints do service
kubectl get endpoints <service_nome>

# 2. DNS lookup do pod
kubectl exec <pod_nome> -- nslookup <service_nome>

# 3. Testar conectividade entre pods
kubectl exec <pod_1> -- ping <pod_2_ip>

# 4. Verificar service
kubectl describe service <service_nome>

# 5. Verificar networking (CoreDNS)
kubectl get pods -n kube-system | grep coredns

# 6. Logs do CoreDNS
kubectl logs -n kube-system -l k8s-app=kube-dns
```

---

### **8. Comandos Úteis de Limpeza**

```bash
# Limpar recursos não utilizados
kubectl delete all --all

# Deletar pods errorados
kubectl delete pod --field-selector=status.phase=Failed

# Limpar completed pods
kubectl delete pod --field-selector=status.phase=Succeeded

# Remover finalizers (se travado)
kubectl patch <tipo>/<nome> -p '{"metadata":{"finalizers":null}}'

# Descartar mudanças locais (apply sem commit)
kubectl replace --force -f arquivo.yaml
```

---

### **9. Export/Apply/Edit**

```bash
# Aplicar YAML
kubectl apply -f arquivo.yaml
kubectl apply -f diretorio/
kubectl apply -f https://url/arquivo.yaml

# Criar recursos
kubectl create -f arquivo.yaml

# Delete por arquivo
kubectl delete -f arquivo.yaml

# Edit recurso (abre editor)
kubectl edit deployment <deploy_nome>

# Edit por arquivo
kubectl edit -f arquivo.yaml

# Export recurso para YAML
kubectl get deployment <deploy_nome> -o yaml > deploy.yaml

# Export todos os resources
kubectl get all --all-namespaces -o yaml > backup.yaml

# Get em JSON
kubectl get pod <pod> -o json

# Patch rápido
kubectl patch deployment <deploy> -p '{"spec":{"replicas":3}}'
```

---

### **10. Comandos Avançados**

```bash
# Port-forward múltiplas portas
kubectl port-forward svc/<service> 8080:80 8443:443

# Port-forward em background
nohup kubectl port-forward svc/<service> 8080:80 > /dev/null 2>&1 &

# Proxy API (acessar API server)
kubectl proxy --port=8001

# Executar comando em todos os pods
kubectl get pods -o name | xargs -I {} kubectl exec {} -- <comando>

# Label/Anotação
kubectl label pod <pod> app=novo-app
kubectl annotate pod <pod> description="minha app"

# Copy de/para container
kubectl cp <pod>:/caminho/remoto /caminho/local
kubectl cp /caminho/local <pod>:/caminho/remoto

# Executar com privilégios (se necessário)
kubectl exec -it <pod> -- privileged
```

---

## 🚀 **COMANDOS MISTOS & WORKFLOWS**

### **Workflow Rápido de Debug**
```bash
# 1. Ver status geral
kubectl get all

# 2. Pod com problema
kubectl get pods -w

# 3. Descrever pod específico
kubectl describe pod <pod_comproblema>

# 4. Logs do pod
kubectl logs <pod_comproblema> --previous

# 5. Testar conectividade
kubectl exec -it <pod_comproblema> -- ping 8.8.8.8

# 6. Ver resources
kubectl top nodes
kubectl top pods
```

### **Workflow de Deploy**
```bash
# 1. Aplicar configuração
kubectl apply -f deployment.yaml

# 2. Verificar rollout
kubectl rollout status deployment/<nome>

# 3. Escalar se necessário
kubectl scale deployment/<nome> --replicas=5

# 4. Verificar serviços
kubectl get svc

# 5. Testar acesso
kubectl port-forward svc/<service> 8080:80
```

### **Limpeza Rápida**
```bash
# Docker
docker system prune -a --volumes

# Kubernetes - limpar namespace
kubectl delete all --all

# Kubernetes - limpar configmaps/secrets antigos
kubectl get configmaps --all-namespaces | grep 'old\|test' | awk '{print $2}' | xargs -I {} kubectl delete configmap {} -n <namespace>

# Verificar recursos órfãos
kubectl get all -o name | grep -v 'service\|deployment\|pod'
```

---

## 📝 **DICAS IMPORTANTES**

1. **Sempre use `--namespace/-n`** em ambientes com múltiplos namespaces
2. **`--dry-run=client`** antes de aplicar mudanças destrutivas
3. **`kubectl apply --prune`** limpa recursos não declarados
4. **Use labels consistentes** para filtros eficientes
5. **Monitore events** (`kubectl get events`) para entender problemas
6. **Container logs → Node logs** se container nem inicia
7. **`kubectl get all`** mostra recursos principais do namespace
8. **`kubectl api-resources`** lista todos os resources disponíveis

---

## 🔧 **FERAMENTAS ÚTEIS**

```bash
# Instalar stern (logs múltiplos pods)
brew install stern  # Mac
choco install stern  # Windows

# Usar stern
stern <deployment_nome>

# Instalar k9s (TUI Kubernetes)
brew install k9s

# Instalar kubectx/kubens (troca rápida de contexto/namespace)
brew install kubectx

# Trocar contexto rapidamente
kubectx

# Trocar namespace rapidamente
kubens
```

---

## 📂 **ESTRUTURA DE ARQUIVOS ÚTIL**

```
projeto/
├── k8s/
│   ├── base/           # Configurações base
│   ├── overlays/       # Overrides por ambiente
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   └── kustomization.yaml
├── deployments/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── configmap.yaml
└── scripts/
    ├── debug.sh
    ├── deploy.sh
    └── cleanup.sh
```

---

## 🚨 **CHECKLIST DE TROUBLESHOOTING**

### **Container/Pod não inicia**
- [ ] `docker logs` / `kubectl logs`
- [ ] `docker inspect` / `kubectl describe`
- [ ] Verificar imagem e registry
- [ ] Verificar recursos (memória/CPU)
- [ ] Verificar portas em conflito
- [ ] Checar network policies

### **Performance ruim**
- [ ] `docker stats` / `kubectl top`
- [ ] Limite de resources definido?
- [ ] Liveness/readiness probes
- [ ] Node com recursos suficientes
- [ ] I/O de disco (volumes)

### **Rede/Connectivity**
- [ ] Service endpoints ativos?
- [ ] DNS funcionando (`nslookup`)
- [ ] NetworkPolicy permitindo tráfego?
- [ ] Ingress configurado corretamente
- [ ] Portas expostas corretamente

### **Persistência de Dados**
- [ ] Volume criado e montado?
- [ ] Permissões do volume
- [ ] StorageClass disponível
- [ ] PVC bound?
- [ ] Path correto no container

---

## 🔗 **LINKS ÚTEIS**

- [Docker Docs](https://docs.docker.com/)
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [Kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Docker CLI Reference](https://docs.docker.com/engine/reference/commandline/cli/)

---

**Última atualização:** Maio 2026  
**Versão:** 1.0

> Este guia foi criado para agilizar o troubleshooting diário. Consulte a documentação oficial para detalhes completos de cada comando.
#   k 8 s - d o c k e r - s u r v i v a l - k i t  
 