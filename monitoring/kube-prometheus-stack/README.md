# Monitoring im sharvester / RKE2 Main-Cluster

Dieses Fleet-Bundle installiert den Community-`kube-prometheus-stack` im Namespace
`monitoring`: Prometheus, Grafana, Alertmanager, Prometheus Operator,
`kube-state-metrics` und `node-exporter`. Das Chart ist fest auf `96.9.5`
gepinnt (Chart-Mindestversion Kubernetes 1.25). Die Kubernetes-CRDs und die
clusterweiten Monitoring-Berechtigungen werden durch das Chart bereitgestellt.

## Speicher

| Komponente | StorageClass | Angefordert |
| --- | --- | ---: |
| Prometheus | `main-longhorn` (3 Replikate) | 50 GiB |
| Grafana | `main-longhorn` (3 Replikate) | 10 GiB |
| Alertmanager | `main-longhorn` (3 Replikate) | 2 GiB |

Das sind **62 GiB logischer Speicher**; mit Longhorn-Replikationsfaktor 3
ungefähr 186 GiB physisch vor Overhead/Snapshots. Vor der Bereitstellung
freien Speicher im Main-Cluster prüfen. Die Retention beträgt 15 Tage,
mit einer zusätzlichen ungefähren Größenbegrenzung von 40 GB für Prometheus.
Longhorn-Replikation ersetzt kein Backup.

## Übernahme in die vorhandene GitOps-Struktur

1. Den Ordner `monitoring/kube-prometheus-stack/` in das **interne Infra-GitLab**
   (`industrial-data-platform-quarkus-infra`) kopieren. Keine Secrets einchecken.
2. Prüfen, ob das bestehende Fleet-`GitRepo` dieses Verzeichnis bereits über
   einen übergeordneten Pfad einsammelt. Falls nicht, den Pfad
   `monitoring/kube-prometheus-stack` zu dessen `spec.paths` hinzufügen.
   **Nur den Main-Cluster** als Ziel verwenden. Für einen Helm-Stack mit CRDs
   muss Fleet ausreichende Cluster-Berechtigungen haben.
3. Änderungen zunächst prüfen, dann nach `origin` pushen. `public` nur bei
   gewünschter Veröffentlichung ebenfalls aktualisieren.
4. Fleet sollte das Chart installieren. Helm lädt auch Chart-Dependencies aus
   öffentlichen OCI-Registries (u. a. `ghcr.io`); dafür benötigt der
   Fleet-Controller bzw. Helm-Job Netzwerkzugang.

Dieses Paket ändert nicht automatisch eine bestehende Fleet-`GitRepo`-Ressource,
da deren Name/Namespace/Cluster-Target aus dem lokalen Main-Cluster bestimmt
werden muss. Es wurde auch **nicht direkt im Cluster deployed**.

## Prüfung vor der Installation

```bash
kubectl config current-context
kubectl version --client
kubectl get nodes -o wide
kubectl get storageclass main-longhorn
kubectl get pods -A | grep -Ei 'prometheus|grafana|alertmanager' || true
```

Für die tatsächliche Kubernetes-Version:

```bash
kubectl version
```

Das Chart benötigt Kubernetes >=1.25. Falls `monitoring` noch nicht existiert,
kann Fleet den Default-Namespace anlegen; bei Bedarf vorher explizit:

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
```

## Nach dem Fleet-Deployment

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get pvc
kubectl -n monitoring get prometheus,alertmanager
kubectl -n monitoring get servicemonitor,podmonitor
kubectl -n monitoring get svc | grep -E 'grafana|prometheus'
```

Alle PVCs sollten `Bound` sein und die erwartete StorageClass
`main-longhorn` verwenden.

Grafana zunächst lokal öffnen (kein externer Ingress):

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
```

Danach `http://localhost:3000` im Browser öffnen. Standardbenutzer `admin`;
Passwort liegt in einem bei Installation erzeugten Kubernetes-Secret:

```bash
kubectl -n monitoring get secret kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 --decode
```

Das Passwort nicht in Git oder Screenshots veröffentlichen.

Prometheus zur Diagnose lokal:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090
```

Anschließend `http://localhost:9090/targets` öffnen. Die Kontrollkomponenten
`kubeControllerManager`, `kubeScheduler`, `kubeEtcd`, `kubeProxy` sind für die
erste RKE2-Installation bewusst deaktiviert; nach separater Endpoint-Prüfung
können wir sie später aktivieren.

Die Selektoren lassen ServiceMonitors und PodMonitors aus anderen Namespaces
zu. Der Go-Collector besitzt aktuell **noch keinen `/metrics`-Endpunkt**; für
ihn müssen wir diesen zuerst ergänzen und danach einen PodMonitor anlegen.
Solange das nicht geschehen ist, gibt es noch keinen SPS-Status in Prometheus
oder in der Angular-UI.

## Sicherheits- und Betriebsaspekte

- Kein Ingress für Grafana, Prometheus oder Alertmanager in diesem ersten Schritt.
- Grafana-Passwort nicht in Git speichern; für einen dauerhaften Betrieb
  später auf ein extern verwaltetes Secret und gegebenenfalls Keycloak-OIDC umstellen.
- Alertmanager ist installiert, aber externe Benachrichtigungskanäle sind noch
  nicht eingerichtet.
- Longhorn-Volumes können je nach Node- und Storage-Auslastung zusätzlichen
  Platz für Snapshots/Overhead benötigen.
- Ein Helm-Upgrade kann ein separates CRD-Upgrade erfordern. Chart-Version nicht
  unkontrolliert erhöhen.
- Für das gesamte Main-Cluster-Monitoring ist zusätzlicher Ressourcenverbrauch
  zu erwarten; bei Bedarf `values.yaml` nach erster Messung nachjustieren.

## Rücknahme

Ein Entfernen des Fleet-Pfads/Helm-Releases kann die Monitoring-Ressourcen
löschen; persistente PVCs sind gesondert auf ihren Retain/Delete-Lifecycle zu
prüfen. **Nicht die Volumes löschen, ohne den Datenverlust zu berücksichtigen.**
