
# Day 4 – Kubernetes Application Lifecycle Management

**Kubernetes Deployment:** `claimdeploy`  
**Docker Hub Repository:** `mdfarhaan42/claimdesk`  
**Service Endpoint:** `http://127.0.0.1:30080/claims`

---

## Req 1 – Docker Hub repository containing both v1 and v2 images

**Description:** Push both application image versions to Docker Hub and verify that both tags exist.

**Commands:**

```bash
docker tag localhost/claimdesk:v1 docker.io/mdfarhaan42/claimdesk:v1
docker push docker.io/mdfarhaan42/claimdesk:v1

docker tag localhost/claimdesk:v2 docker.io/mdfarhaan42/claimdesk:v2
docker push docker.io/mdfarhaan42/claimdesk:v2
```

**Output:**

```text
Writing manifest to image destination
```

**Docker Hub Repository:**

https://hub.docker.com/r/mdfarhaan42/claimdesk/tags

**Screenshot:** `re1.png`

---

## Req 2 – Successful deployment of version v1

**Description:** Deploy version v1 and verify that the Deployment is running successfully.

**Commands:**

```bash
kubectl set image deployment/claimdeploy claim=mdfarhaan42/claimdesk:v1
kubectl rollout status deployment/claimdeploy
kubectl get deployment claimdeploy -o wide
```

**Output:**

```text
deployment.apps/claimdeploy image updated
deployment "claimdeploy" successfully rolled out

NAME         READY   UP-TO-DATE   AVAILABLE   CONTAINERS   IMAGES
claimdeploy  3/3     3            3           claim        mdfarhaan42/claimdesk:v1
```

**Screenshot:** `Screenshot 2026-12-17 173030.png`

---

## Req 3 – Successful rolling update from v1 to v2

**Description:** Update the application image from v1 to v2 and verify successful rollout.

**Commands:**

```bash
kubectl set image deployment/claimdeploy claim=mdfarhaan42/claimdesk:v2
kubectl rollout status deployment/claimdeploy
kubectl get deployment claimdeploy -o wide
kubectl rollout history deployment/claimdeploy
```

**Output:**

```text
deployment.apps/claimdeploy image updated
deployment "claimdeploy" successfully rolled out

NAME         READY   UP-TO-DATE   AVAILABLE   CONTAINERS   IMAGES
claimdeploy  3/3     3            3           claim        mdfarhaan42/claimdesk:v2
```

**Screenshot:** `Screenshot 2026-12-17 173914.png` and `Screenshot 2026-12-17 173955.png`

---

## Req 4 – API responses showing the difference between the two versions

**Description:** Verify the API response from both versions of the application.

**Command:**

```bash
curl http://127.0.0.1:30080/claims
```

**Output from v1:**

```json
[{"policy_number":"MM-POL-10001","customer_name":"Bindu Test","claim_type":"motor","amount":"45000.00","description":"Vehicle accident claim","id":1,"status":"submitted"}]
```

**Output from v2:**

```json
[{"policy_number":"MM-POL-10001","customer_name":"Bindu Test","claim_type":"motor","amount":"45000.00","description":"vehicle accident claim","id":1,"status":"submitted"}]
```

**Difference:** Version v1 displays `Vehicle accident claim`, while version v2 displays `vehicle accident claim`.

**Screenshots:** `Screenshot 2026-12-17 173838.png`, `Screenshot 2026-12-17 173914.png`, `Screenshot 2026-12-17 173944.png`

---

## Req 5 – Successful rollback from v2 to v1

**Description:** Roll back the Deployment to the previous version and verify that v1 is running.

**Commands:**

```bash
kubectl rollout undo deployment/claimdeploy
kubectl rollout status deployment/claimdeploy
kubectl get deployment claimdeploy -o wide
kubectl get deployment claimdeploy -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

**Output:**

```text
deployment.apps/claimdeploy rolled back
deployment "claimdeploy" successfully rolled out

mdfarhaan42/claimdesk:v1
```

**Screenshot:** `Screenshot 2026-12-17 173612.png`

---

## Req 6 – Scaling from 2 to 5 replicas and then from 5 to 1 replica

**Description:** Scale the Deployment up to five replicas and then reduce it to one replica.

**Commands – Scale from 2 to 5:**

```bash
kubectl scale deployment claimdeploy --replicas=2
kubectl scale deployment claimdeploy --replicas=5
kubectl get pods -l app=claimdeploy
```

**Recorded output:**

```text
deployment.apps/claimdeploy scaled
deployment.apps/claimdeploy scaled

NAME                           READY   STATUS
claimdeploy-78cc77fc4c-2xm87   1/1     Running
claimdeploy-78cc77fc4c-8ppgm   1/1     Running
claimdeploy-78cc77fc4c-crm9j   1/1     Running
claimdeploy-78cc77fc4c-f5rw4   1/1     Running
claimdeploy-78cc77fc4c-wgx rj  1/1     Running
```

**Commands – Scale from 5 to 1:**

```bash
kubectl scale deployment claimdeploy --replicas=1
kubectl get pods -l app=claimdeploy
```

**Recorded final output:**

```text
NAME                           READY   STATUS    RESTARTS
claimdeploy-78cc77fc4c-z7tpj   1/1     Running   0
```

**Screenshots:** `5 replicals.png`, `Screenshot 2026-12-17 174008.png`, `Screenshot 2026-12-17 174017.png`, `Screenshot 2026-12-17 174032.png`

---

## Req 7 – Automatic recovery following Pod deletion and container failure

### Req 7A – Pod deletion and automatic recovery

**Description:** Delete a Pod and verify that Kubernetes automatically creates a replacement Pod.

**Commands:**

```bash
kubectl get pods -l app=claimdeploy
kubectl delete pod claimdeploy-6845fd96bd-6r4rs
kubectl get pods -l app=claimdeploy -w
```

**Output:**

```text
pod "claimdeploy-6845fd96bd-6r4rs" deleted from default namespace

NAME                           READY   STATUS    RESTARTS
claimdeploy-6845fd96bd-94fsg   1/1     Running   0
claimdeploy-6845fd96bd-ccwzw   1/1     Running   0
claimdeploy-6845fd96bd-v2wxz   1/1     Running   0
```

**Result:** Kubernetes automatically created a replacement Pod after deletion.

**Screenshot:** `Screenshot 2026-12-17 174139.png`

### Req 7B – Container failure and automatic restart

**Description:** Cause a container to exit and verify that Kubernetes restarts it.

**Commands to execute:**

```bash
kubectl get pods -l app=claimdeploy
```

Choose one Pod name from the output and run:

```bash
kubectl exec POD_NAME -- sh -c 'kill 1'
```

Check the restart count:

```bash
kubectl get pods -l app=claimdeploy
```

**Expected evidence:** The selected Pod should show an increased `RESTARTS` count after the container exits. Capture the actual terminal output.

**Status:** This test still needs to be performed and captured.

---

## Final Deployment Verification

**Commands:**

```bash
kubectl get deployment claimdeploy -o wide
kubectl get pods -l app=claimdeploy
```

**Recorded final state:**

```text
NAME         READY   UP-TO-DATE   AVAILABLE   CONTAINERS   IMAGES
claimdeploy  3/3     3            3           claim        mdfarhaan42/claimdesk:v1
```

**Result:** The Deployment was running three replicas using image v1.


