# Healthcare Microservices on Docker Desktop Kubernetes

These manifests deploy **PatientService, NotificationService, AuthenticationService, and HealthcareGateway** into the `healthcare` namespace. RabbitMQ stays in your existing Docker container.

## Port assumptions

Your earlier PatientService and NotificationService logs showed `http://[::]:8080`. Thus Kubernetes uses **container port 8080** for all three services, with separate ClusterIP DNS names. Verify AuthenticationService's actual internal port and change its manifest if necessary. Docker host ports `8082` and `8084` are not Kubernetes container ports.

## 1. Prerequisites

- Enable Kubernetes in Docker Desktop and run `kubectl get nodes`.
- Check actual local image names with `docker images`; replace `patientservice:v5`, `notificationservice:v3`, , `authenticationservice:v1`, and `healthcaregateway:latest` in the YAML if needed. Images must be available to the Kubernetes image runtime, or pushed to a registry. If you get `ImagePullBackOff`, inspect image names and runtime availability.
- RabbitMQ's Docker container must publish AMQP port 5672 to the Windows host. Verify with `docker port healthcare-RabbitMQ`. Port 15672 is only the management UI.
- SQL Server must be reachable from Kubernetes. Use a host-accessible SQL Server address or managed database, not `localhost` inside the pod.
- These are development manifests. The AuthenticationService may need additional JWT/DB environment variables from your existing Docker setup; add them before use.

## 2. Create namespace and secrets

Run from this directory in PowerShell:

```powershell
kubectl apply -f namespace.yaml
```

Create the RabbitMQ URI using a **rotated** password and percent-encode special characters in URI userinfo. For Docker Desktop Kubernetes, `host.docker.internal` is the intended host endpoint, assuming Docker publishes port 5672. This is NOT the Docker container name.

For safety, create the Kubernetes secret from environment variables in your current PowerShell session rather than storing credentials in a YAML file:

```powershell
$env:RABBITMQ_URI = 'amqp://admin:URL_ENCODED_ROTATED_PASSWORD@host.docker.internal:5672'
$env:PATIENT_DB = 'Server=host.docker.internal,1433;Database=PatientDB;User Id=YOUR_DB_USER;Password=YOUR_DB_PASSWORD;TrustServerCertificate=True;'
kubectl -n healthcare create secret generic healthcare-connections --from-literal=rabbitmq-uri="$env:RABBITMQ_URI" --from-literal=patient-db="$env:PATIENT_DB"
Remove-Item Env:RABBITMQ_URI,Env:PATIENT_DB
```

**Change the `ConnectionStrings__PatientDB` key** in `patientservice.yaml` if your app uses a different configuration name. Prefer secure secret management for production. If the secret already exists, update it rather than creating a duplicate.

## 3. Deploy

```powershell
kubectl apply -k .
kubectl get pods,services -n healthcare
kubectl rollout status deployment/patientservice -n healthcare
kubectl rollout status deployment/notificationservice -n healthcare
kubectl rollout status deployment/authenticationservice -n healthcare
kubectl rollout status deployment/healthcaregateway -n healthcare
```

## 4. Logs

```powershell
kubectl logs -n healthcare deployment/patientservice --tail=100
kubectl logs -n healthcare deployment/notificationservice --tail=100
kubectl describe pod -n healthcare -l app=patientservice
```

## 5. Test with port forwarding (separate terminals)

```powershell
kubectl -n healthcare port-forward service/patientservice 8082:8080
kubectl -n healthcare port-forward service/notificationservice 8084:8080
kubectl -n healthcare port-forward service/authenticationservice 8083:8080
kubectl -n healthcare port-forward service/healthcaregateway 5000:5000
```

`8083` is used for AuthenticationService because the supplied `8082` conflicts with PatientService. Stop any existing Docker container publishing the same host ports before using port-forward, or select other free local ports.

Test `http://localhost:8082/api/patients` only if your PatientService route matches it. If JWT is validated **only at Ocelot**, do not expose PatientService publicly in production. The package includes the Ocelot gateway Deployment, but **does not replace your existing ocelot.json**. Update the gateway image/configuration to route downstream requests to `patientservice:8080` and `authenticationservice:8080`; keep your existing JWT bearer authentication configuration and secrets. Confirm gateway internal port is 5000. A Docker container name is not necessarily its image name.

## 6. RabbitMQ verification

Use http://localhost:15672 (if Docker publishes that port) and check queue `healthcare-notifications`, its consumer, and delivery/ack rates. The RabbitMQ URI in Kubernetes must reach the broker's AMQP port 5672. If connection fails, check broker logs, port publishing, credentials, and `host.docker.internal` resolution from the cluster.

## Production notes

Do not expose PatientService/NotificationService/AuthenticationService directly to the internet. Add gateway routing, network policies, TLS, proper service-to-service authentication, persistent broker/database storage, readiness HTTP endpoints, resource limits, and reliable outbox processing before production use. TCP readiness probes only verify the listener, not database or broker health.

## Gateway Ocelot configuration example

In the gateway image/configuration, replace Docker-specific downstream hosts with Kubernetes Service DNS names. For example, the protected patient route should include:

```json
{
  "DownstreamPathTemplate": "/api/patients",
  "DownstreamScheme": "http",
  "DownstreamHostAndPorts": [{"Host": "patientservice", "Port": 8080}],
  "UpstreamPathTemplate": "/gateway/patients",
  "UpstreamHttpMethod": ["GET", "POST"],
  "AuthenticationOptions": {"AuthenticationProviderKeys": ["Bearer"]}
}
```

This is one route object to merge into your existing `Routes` array, **not a complete ocelot.json**. Keep the existing authentication/login route and JWT settings. For local tests use `kubectl -n healthcare port-forward service/healthcaregateway 5000:5000`, provided Docker is not already binding host port 5000.
