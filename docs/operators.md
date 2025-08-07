# Operators

## [CloudNativePG](./CloudNativePG.md)

## [CrunchyData](./CrunchyData.md)

## [Stolon](./stolon.md)

## [StackGres](./stackgres.md)

## [Zalondo](./zalando.md)

## [KubeDB](./kubedb.md)

| **Feature**                     | **CloudNativePG**                         | **CrunchyData**                          | **Stolon**                               | **Zalando**                              | **StackGres**                            | **KubeDB**                              |
|----------------------------------|--------------------------------------------|-------------------------------------------|-------------------------------------------|--------------------------------------------|-------------------------------------------|-------------------------------------------|
| **Clustering / HA**             | ✅ Native (sync/async replication)         | ✅ Native (HA with Patroni)               | ✅ Uses etcd-based HA control plane        | ✅ Native (uses Patroni)                   | ✅ Native clustering with pooler support   | ✅ Native (replicaSet, sentinel, etc.)     |
| **Proxy (built-in)**            | ❌ External (manual setup)                 | ⚠️ pgBouncer bundled (optional)           | ✅ Built-in proxy component                | ❌ External (pgBouncer separately)         | ✅ Built-in pgBouncer support              | ✅ Built-in (pgBouncer, ProxySQL)          |
| **User and Role Management**    | ⚠️ Limited (via initSQL)                  | ✅ Rich (via CRDs or SQL jobs)             | ❌ Manual only                             | ✅ Native via CRD (`users:`)               | ✅ Native via CRD (`users`, `roles`)       | ✅ Declarative via CRDs                    |
| **Multiple Users**              | ⚠️ Via init SQL                            | ✅ Declarative via CRDs                   | ❌ Manual                                  | ✅ CRD-based                               | ✅ Declarative in `SGUser` CRD             | ✅ Declarative in `PostgresUser` CRD       |
| **Multiple Databases**          | ⚠️ Via init SQL                            | ✅ Declarative via `pgDatabases` CRD       | ❌ Manual                                  | ✅ `databases:` field in CRD               | ✅ Declarative via `SGDatabase` CRD        | ✅ Declarative via `PostgresDatabase` CRD  |
| **Monitoring**                  | ✅ Built-in Prometheus exporter            | ✅ Integrated (Crunchy Monitoring stack)  | ❌ Manual                                  | ⚠️ Exporter support (opt-in)              | ✅ Prometheus + Grafana integrated         | ✅ Built-in (Prometheus exporter)          |
| **Backup Support**              | ✅ Native (Barman-based, scheduled)        | ✅ pgBackRest, scheduled                   | ❌ Not included                            | ✅ WAL-G / custom hooks                    | ✅ WAL-G, barman, schedule CRDs            | ✅ Stash integration, WAL archiving        |
| **Streaming Replication**       | ✅ Yes                                     | ✅ Yes                                     | ✅ Yes                                     | ✅ Yes                                     | ✅ Yes                                     | ✅ Yes                                     |
| **Failover / Self-healing**     | ✅ Built-in                                | ✅ Built-in (Patroni)                     | ✅ Yes (leader election)                   | ✅ Built-in (Patroni-based)                | ✅ Automatic failover & health checks      | ✅ Built-in failover                       |
| **UI / Dashboard**              | ❌ CLI / YAML only                         | ✅ Web UI available                        | ❌ None                                    | ❌ None                                    | ✅ Web UI (StackGres Studio)               | ❌ None                                    |
| **Custom SQL Hooks**            | ✅ `postInitApplicationSQL`/SQL refs       | ✅ via SQL hooks & job config             | ❌ Manual                                  | ⚠️ InitContainers in Spilo                | ✅ `InitSQL`, `ConfigSQL` CRDs             | ✅ Init/Post hooks via CRD or secrets      |
| **Schema/Table Management**     | ❌ Manual (via SQL)                        | ❌ Manual (via SQL)                        | ❌ Manual                                  | ❌ Manual                                  | ⚠️ InitSQL or manually                     | ⚠️ InitSQL or manually                     |
| **Secrets / Credentials Mgmt**  | ⚠️ Manual secret injection                 | ✅ Built-in Secret generation             | ❌ Manual                                  | ✅ User secrets managed                    | ✅ Passwords, TLS, Secrets managed         | ✅ Built-in secret handling                |
| **Kubernetes Native CRDs**      | ✅ Yes (well designed, GitOps-friendly)    | ✅ Yes                                     | ⚠️ Minimal CRDs                            | ✅ Yes                                     | ✅ Very rich CRDs                          | ✅ Very rich CRDs                          |
| **Data Encryption at Rest**     | ✅ Yes (via PVC or cloud native)           | ✅ Yes                                     | ⚠️ External volume level only              | ✅ Yes                                     | ✅ Full support with TLS, secrets          | ✅ Yes                                     |
| **Support & Community**         | ✅ CNCF project, active community          | ✅ Enterprise (CrunchyData)               | ⚠️ Community-driven                        | ✅ Zalando-backed                          | ✅ Enterprise and community editions       | ✅ AppsCode-backed (active community)      |
