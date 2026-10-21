# MariaDB no Kubernetes (Talos)

Instância MariaDB 11.8 usada **só pelo Nextcloud** (`nextcloud` namespace).
`Service` ClusterIP `mariadb.mariadb.svc.cluster.local:3306`, sem exposição externa.

## Estrutura

| Arquivo | Recurso |
|---|---|
| `namespace.yaml` | `Namespace/mariadb` (sem Pod Security Admission) |
| `configmap.yaml` | `ConfigMap/mariadb-config` (só `TZ`, via `envFrom` no pod) |
| `secret.example.yaml` | template do `Secret/mariadb-secret` (senha do root) |
| `secret.local.yaml` | valores em claro para gerar o sealed — **em `.gitignore`** |
| `sealed-secret.yaml` | `SealedSecret/mariadb-secret` (único segredo versionado) |
| `pvc.yaml` | `PersistentVolumeClaim/mariadb-data` (20Gi, `local-path`) |
| `statefulset.yaml` | `StatefulSet/mariadb` (1 réplica, pod `mariadb-0`, usa o PVC `mariadb-data`) — era `Deployment` até 2026-10-21 |
| `service-headless.yaml` | `Service/mariadb-headless` (headless, `serviceName` do StatefulSet) |
| `service.yaml` | `Service/mariadb` ClusterIP :3306 |
| `networkpolicy.yaml` | default-deny + ingress só do `nextcloud` + egress só DNS |
| `kustomization.yaml` | junta tudo no namespace `mariadb` |
| `database.sql` | referência: DDL do database `nextcloud` (não é aplicado) |

## Aplicar

```bash
# 1. Segredo (só na 1ª vez ou ao rotacionar a senha):
cp secret.example.yaml secret.local.yaml
openssl rand -base64 24        # -> MARIADB_ROOT_PASSWORD em secret.local.yaml
kubeseal --format yaml --controller-namespace kube-system \
  < secret.local.yaml > sealed-secret.yaml     # commite só o sealed-secret.yaml

# 2. Aplicar:
kubectl apply -k .
kubectl -n mariadb rollout status sts/mariadb
```

> **Migração do Secret (feita em 2026-09-03):** o `Secret/mariadb-secret` era
> criado à mão. Sequência: `kubectl -n mariadb delete secret mariadb-secret`,
> depois `kubectl apply -f sealed-secret.yaml`. Como o controller já tinha
> desistido do reconcile (retry esgotado enquanto o Secret não-gerenciado
> existia) e reaplicar o SealedSecret idêntico não força novo reconcile, foi
> preciso uma mudança real de `spec` — daí o `template.metadata.labels` neste
> arquivo. Resultado: `SYNCED=True`, Secret recriado e gerenciado pelo
> SealedSecret.

## Mudanças aplicadas ao migrar para este padrão (2026-09-03)

Partindo do manifesto antigo + estado real do cluster, o repo passou a ser a
fonte da verdade e foi aplicado:

| Item | Antes | Agora |
|---|---|---|
| `spec.strategy` | RollingUpdate (padrão) | **`Recreate`** — evita 2 mysqld no mesmo datadir |
| `--innodb-buffer-pool-size` | `512M` (== limite de RAM, risco OOM) | **`256M`** |
| `resources` | manifesto pedia `500m/512Mi`–`1/1Gi` | req `100m`/`256Mi` · lim `200m`/`512Mi` (valores reais do cluster) |
| Secret | `Secret` aplicado à mão | `SealedSecret` (ver nota acima) |
| `configmap.yaml` | `namespace:` hardcoded, não usado pelo pod | injetado por kustomize + `envFrom` no pod (TZ passa a valer) |
| `namespace.yaml` | criado imperativamente | versionado |
| NetworkPolicy | nenhuma | 3 policies (sem efeito enquanto o CNI for Flannel) |
| Labels `app.kubernetes.io/*` | nenhuma | bloco `labels:` no kustomization (Lens agrupa como "Application") |

> Ao aplicar a mudança do `configMapRef` o Deployment travou com
> `NewReplicaSet: <none>` (glitch do kube-controller-manager, que tinha
> reiniciado 2 dias antes) e o MariaDB ficou fora do ar. Destravado com
> `kubectl -n mariadb scale deploy/mariadb --replicas=0 && ... --replicas=1`.

## Ajuste de desempenho (2026-10-21)

O Nextcloud 35 ganhou uma tela "Database checks" (app `serverinfo`, em
Configurações de administração → Informações do sistema). Ela apontou 2 avisos,
corrigidos com `args` no `deployment.yaml`:

| Parâmetro | Antes | Agora | Por quê |
|---|---|---|---|
| `--tmp-table-size` / `--max-heap-table-size` | 16M (padrão) | **64M** | 81% das tabelas temporárias iam para disco. As que têm TEXT/BLOB vão para disco de qualquer jeito, então o número não zera |
| `--innodb-log-file-size` | 96M (padrão) | **256M** | Redo log pequeno força checkpoints frequentes. O MariaDB redimensiona sozinho na subida (`Resizing redo log from 96.000MiB to 256.000MiB`) |

Ficaram de fora, de propósito: `slow_query_log`/`long_query_time` (dicas, não
avisos) e as 5 dicas de desempenho (taxas de leitura/join, que vêm das
consultas do próprio Nextcloud). As checagens que dependem de contador
(inclusive a de tabelas temporárias) só voltam a ser avaliadas depois de 24 h
de MariaDB no ar, e a tela do Nextcloud guarda o resultado por até 24 h.

O `kubectl apply` mostra `would violate PodSecurity "restricted:latest"`: é só
o `warn` padrão do cluster. O namespace não tem rótulo de PSA e o `enforce`
padrão (`baseline`) aceita o pod.

## Migração Deployment → StatefulSet (2026-10-21)

**Por quê:** o ReplicaSet de um Deployment cria o pod substituto assim que o antigo
entra em encerramento (`kubectl delete pod`, despejo, dreno), sem esperar o
`mysqld` antigo terminar. `ReadWriteOnce` limita a montagem por **node**, não por
pod, e o cluster tem um node só: os dois pods conseguiriam abrir o mesmo datadir
(quem segurava era só a trava do `ibdata1` do InnoDB). O StatefulSet só recria o
`mariadb-0` depois que o anterior sumiu. `strategy: Recreate` cobria só o rollout.

**Como ficou:** mesmo pod template do Deployment, mesmo PVC `mariadb-data` (sem
`volumeClaimTemplates`, para não copiar dados), `serviceName: mariadb-headless`.
O Service `mariadb` (ClusterIP) não mudou, então o Nextcloud não precisou de
ajuste. O PV `pvc-2df4e9da-…` passou a `reclaimPolicy: Retain` (era `Delete`,
padrão do `local-path`): apagar o PVC não apaga mais os dados — se um dia for
preciso liberar o disco, é manual.

**Passos executados** (queda do Nextcloud: ~20 s, em modo de manutenção):

1. PV → `Retain`; `kubectl apply -k . --dry-run=server` com o StatefulSet.
2. Linha de base: versão, 188 tabelas, contagem de `oc_users`, `oc_filecache`,
   `oc_share`, `oc_calendarobjects`, `oc_cards`, `oc_appconfig`, `oc_group_folders`.
3. Nextcloud: `occ maintenance:mode --on` + CronJob `nextcloud-cron` suspenso.
4. `mariadb-dump --all-databases` para fora do cluster (máquina do admin, 77 MB);
   backup do Nextcloud no MinIO/R2 ~30 min antes (`e6a6225d` / `56160dc5`).
5. `kubectl scale deploy/mariadb --replicas=0` → `Shutdown complete`, LSN 7114481263.
6. `kubectl apply -k .` → `mariadb-0` subiu no **mesmo LSN** (sem crash recovery).
7. Conferência: contagens idênticas, `mariadb-check` sem erros, os dois Services
   apontando para o `mariadb-0`. Manutenção desligada, cron reativado e rodado.
8. `kubectl -n mariadb delete deploy mariadb` (deixado escalado em 0 seria um
   risco: escalar de volta recriaria o problema dos dois pods).

**Rollback** (se precisar voltar ao Deployment):

```bash
kubectl -n nextcloud exec deploy/nextcloud -c nextcloud -- php occ maintenance:mode --on
kubectl -n mariadb delete sts mariadb && kubectl -n mariadb wait --for=delete pod/mariadb-0
# deployment.yaml como estava logo antes do commit que o removeu (11.8.9 + tmp 64M + redo 256M):
git show "$(git log -1 --format=%H -- deployment.yaml)^:deployment.yaml" | kubectl -n mariadb apply -f -
kubectl -n mariadb rollout status deploy/mariadb
kubectl -n nextcloud exec deploy/nextcloud -c nextcloud -- php occ maintenance:mode --off
```

Os dados ficam no mesmo PVC nos dois casos; o dump só é necessário se o datadir
estiver danificado.

## Pendências

1. **Sem backup**. Agendar `mariadb-dump` (CronJob) + snapshot do PVC.
2. **Namespace sem Pod Security Admission** e pod sem `securityContext`.
3. ~~Deployment (não StatefulSet)~~ — **resolvido em 2026-10-21** (ver
   "Migração Deployment → StatefulSet").
4. ~~Imagem por tag flutuante `mariadb:11.8`~~ — **resolvido em 2026-10-21**:
   fixada em `mariadb:11.8.9` (a versão que já rodava). Não é digest; patch
   novo exige trocar a tag no `statefulset.yaml`.
