# Kubernetes deployment

Run the Cloud Native Airlines demo on a Kubernetes cluster. The always-on services
(Simulator, NATS, ADS-B, Operations, Flight Tracker, Dispatcher) run as Deployments;
the **Dispatcher launches one ephemeral Flight `Job` per leg** through the Kubernetes
API as simulated time reaches each departure — the same pod-per-leg story as the
Compose setup, but as native Jobs you can watch with `kubectl`.

For a single-host, no-cluster run, use the Compose setup in the repo root instead.

## Prerequisites

- A Kubernetes cluster and `kubectl` pointed at it (`kubectl config current-context`).
- The component images published to a registry the cluster can pull. The manifests
  reference `ghcr.io/cloud-native-airlines/<component>:latest`
  (`adsb`, `simulator`, `operations`, `flight-tracker`, `dispatcher`, and `flight`
  for the per-leg Jobs). Each component's release workflow publishes these.
- If those packages are **private**, give the namespace's `default` ServiceAccount
  an image pull secret so the launched Flight Jobs can pull too:
  ```sh
  kubectl -n cloud-native-airlines create secret docker-registry ghcr \
    --docker-server=ghcr.io --docker-username=<user> --docker-password=<token>
  kubectl -n cloud-native-airlines patch serviceaccount default \
    -p '{"imagePullSecrets":[{"name":"ghcr"}]}'
  ```

## Deploy

```sh
kubectl apply -f deploy/kubernetes/
```

This creates the `cloud-native-airlines` namespace and all services. The Dispatcher
reads the Simulator clock and materializes the run's schedule in Operations
immediately, but launches nothing while the clock is **paused**.

Wait for the core services to be ready:

```sh
kubectl -n cloud-native-airlines rollout status deploy/operations
kubectl -n cloud-native-airlines get pods
```

## Open the UIs

The manifests expose everything as in-cluster `ClusterIP` Services. Port-forward the
ones you want:

```sh
kubectl -n cloud-native-airlines port-forward svc/flight-tracker 8090:8080  # map UI
kubectl -n cloud-native-airlines port-forward svc/simulator       8000:8000  # sim UI
kubectl -n cloud-native-airlines port-forward svc/operations     18082:8080  # ops dashboard
```

Then open <http://localhost:8090> (or the Simulator at <http://localhost:8000>) and
press **Play**.

> Expose them for real with an Ingress or `Service type: LoadBalancer` if you'd
> rather not port-forward — left out here to keep the manifests cluster-agnostic.

## Watch the pods come and go

As simulated time reaches each leg's departure, the Dispatcher creates a Flight Job:

```sh
kubectl -n cloud-native-airlines get jobs -l app=flight -w
kubectl -n cloud-native-airlines get pods -l app=flight            # Running, then Completed
kubectl -n cloud-native-airlines logs -l cna.flight=CNA0101 --tail=20
```

Each Job runs its leg — streaming positions to ADS-B and a departure/arrival to
Operations — then completes on landing. Finished Jobs are cleaned up automatically
after `FLIGHT_TTL_SECONDS` (default 300s; set it to `0` on the Dispatcher to keep
them indefinitely).

## How a leg becomes a Job

The Dispatcher image is the same one Compose uses; the manifest just selects the
Kubernetes backend with `DISPATCHER_LAUNCHER=kubernetes`. The Dispatcher then:

- creates a `batch/v1` Job named `flight-<flightnumber>-<instance>` in its own
  namespace (`DISPATCHER_NAMESPACE`, from the downward API),
- labels it `app=flight`, `cna.flight`, `cna.run_id`, `cna.instance_id`,
  `cna.aircraft_id` for selection,
- sets `backoffLimit: 0` (a leg flies or fails, no retries) and
  `ttlSecondsAfterFinished` for cleanup,
- passes the leg's plan and the `nats`/`adsb`/`operations` URLs as env, resolved
  through cluster DNS.

The RBAC in [60-dispatcher.yaml](60-dispatcher.yaml) grants exactly this: manage
`jobs` and read `pods`/`pods/log` in the namespace.

## Re-run and tear down

- **Reset in place:** press **Reset** in the Simulator UI (new run id, clock back to
  the start, paused). The Dispatcher notices the new run, re-materializes the
  schedule, and flies it again on **Play**.
- **Tear down:** `kubectl delete -f deploy/kubernetes/` (or
  `kubectl delete namespace cloud-native-airlines`).

## Notes

- **Storage is ephemeral.** Both PostgreSQL Deployments use an `emptyDir`, so their
  data is cleared if the pod restarts. That's fine for a demo (the simulator resets
  per run); swap in a PersistentVolumeClaim for durability.
- **Credentials are demo-only** (`adsb`/`adsb`, `operations`/`operations`), inlined
  to keep the manifests readable. Move them to a `Secret` for anything real.
- **Pin a version** by replacing the `:latest` image tags with a released version.
