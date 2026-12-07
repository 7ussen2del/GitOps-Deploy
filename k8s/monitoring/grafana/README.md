# Grafana

Grafana is intentionally deployed without dashboards or dashboard provisioning.

After the pod is ready, port-forward the service:

    kubectl -n monitoring port-forward svc/grafana 3000:3000

Sign in with username admin and the password stored in AWS Secrets Manager as
autodeploy/prod/monitoring.GRAFANA_ADMIN_PASSWORD.

Add the Prometheus data source manually:

- Type: Prometheus
- URL: http://prometheus.monitoring.svc.cluster.local:9090
- Access: Server (default)

Grafana's SQLite database and settings are stored on the grafana-data PVC.
