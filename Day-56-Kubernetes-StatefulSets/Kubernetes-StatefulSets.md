# Kubernetes StatefulSets

## Task
Deployments work great for stateless apps, but what about databases? You need stable pod names, ordered startup, and persistent storage per replica. Today you learn StatefulSets — the workload designed for stateful applications like MySQL, PostgreSQL, and Kafka.

--

# Task 1: Understand the Problem — Deployment

This task is designed to show  why **Kubernetes Deployments are not always suitable for stateful applications like databases**.

### Step 1: Create a Deployment with 3 Nginx replicas

Create a file:
```bash 
vi deployment.yaml 
```
Add the following:
```YAML 

apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80

```

Save the file and apply it:

```bash
kubectl apply --f deployment.yaml
```

### Step 2: Check the Pod names
```bash 
kubectl get pods
```
OUTPUT:
![alt text](image.png)

### Step 3: Delete one Pod

Pick one Pod and delete it:
```bash 
kubectl delete pod <pod name> 

# for example 
kubectl delete pod app-7d9f8c6b4d-x2abc

```

Now check again:
```bash 
kubectl get pods 
```
OUTPUT:
![alt text](image-1.png)

The Deployment's ReplicaSet controller will notice that only two replicas remain and create a replacement Pod to bring the replica count back to 3.

However, the replacement will have a **different Pod name**.

### Why is this a problem for databases?
Imagine a database cluster with 3 database nodes:

- Database Node 0
- Database Node 1
- Database Node 2

Each node might have its own responsibilities, data, replication state, or cluster identity.

With a Deployment, if a Pod is deleted:
- Kubernetes creates a replacement with a new random name.
- Pod identity is not guaranteed to remain the same.
- It becomes harder for cluster members to identify one another consistently by Pod identity.
- Applications that rely on stable node identities can face complications.


For example, a distributed database may expect its nodes to be consistently identifiable as `db-0`, `db-1`, and  `db-2`.

That's where a StatefulSet comes in: it provides stable Pod identities, such as `db-0`, `db-1`, and `db-2`, even when those Pods are recreated.

#### Verify: Why would random pod names be a problem for a database cluster?

If Pods in a database cluster keep getting recreated with different names, it becomes difficult to maintain a stable identity for each database node. We may have difficulty associating a specific node with its role, replication state, and persistent data. In distributed databases, each node may have its own identity and responsibilities, so stable identity is important for cluster coordination, replication, and recovery.

Interview-ready answer
- In a Deployment, Pods are replaceable and their names are not stable. For stateless applications, this is perfectly fine, but for a database cluster, each node may have its own identity, replication role, and persistent data. If a Pod is recreated with a different identity, it can complicate node identification, replication, and data association. StatefulSets solve this by providing stable Pod identities and dedicated persistent storage for each replica.

The key concept to remember
- **Deployment:** Pods are interchangeable.
- **StatefulSet:** Pods have individual identities.


For example:

```
StatefulSet Pod               Identity


db-0                ->     Database node 0

db-1                ->     Database node 1

db-2                ->     Database node 2

```

If `db-1` crashes, Kubernetes recreates `db-1`, not some entirely new identity like `db-x7p9q`.

# Task 2: Create a Headless Service
Repeate The Task-01 Again and come to this Task afterwards 

In this Task we are going to create a **Headless Service**, which is important for StatefulSets because it allows each Pod to be individually discoverable through DNS

### Step 1: Create the manifest
Create a file:
```bash 
vi headless-service.yaml
```
Add the following: 
```YAML 

apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
spec:
  clusterIP: None
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```
### Step 2: Apply it
```bash 
kubectl apply -f headless-service.yaml
```

### Step 3: Verify
```bash 
kubectl get svc 
```
OUTPUT:
![alt text](image-2.png)

- A Headless Service creates individual DNS entries for each pod instead of load-balancing to one IP. StatefulSets require this.

####  Why `clusterIP: None` ?

Normally, a Service gets a virtual IP (`ClusterIP`), and traffic to that IP is load-balanced across matching Pods.

A Headless Service skips that virtual IP. Instead, Kubernetes DNS can return the individual Pod IP addresses, allowing clients to discover and communicate with specific Pods.

For StatefulSets, this enables stable DNS identities such as:
`nginx-0.nginx-headless.default.svc.cluster.local`

#### Verify: What does the `CLUSTER-IP` column show?

`Verified: CLUSTER-IP = None`

What does this mean?
- Normally, a Kubernetes Service gets a ClusterIP, which acts as a virtual IP and load-balances traffic across matching Pods.

our Headless Service
```YAML 
clusterIP: None
```
does not create a virtual IP for load balancing. Instead, Kubernetes DNS can return the IP addresses of the individual Pods that match the Service selector.

our selector is also correct:
```YAML 
selector:
  app: nginx
```
- This means the Service will discover Pods carrying the label `app: nginx`.

# Task 3: Create a StatefulSet

This is the most important task so far because now we'll see how a StatefulSet manages **stable Pod identity** and **dedicated storage for each replica**.

Unlike a Deployment, a StatefulSet creates Pods in an ordered sequence by default:

`web-0 → web-1 → web-2`

It waits for the preceding Pod to become Ready before creating the next one.

### Step 1: Create the StatefulSet YAML
Create the manifest:
```bash 
vi statefulset.yaml
```

ADD:
```YAML 
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: nginx-headless
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
          volumeMounts:
            - name: web-data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: web-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 100Mi
```

### Step 2: Understand the important parts

`serviceName: nginx-headless` ->     Connects the StatefulSet to your Headless Service

`replicas: 3` ->   Creates three Pods

`matchLabels: app: nginx`   -> Matches the Pod labels

`volumeClaimTemplates`     -> Automatically creates a separate PVC for each Pod

`name: web-data`           -> PVC name prefix

`storage: 100Mi`          ->    Each Pod requests 100Mi of storage

`ReadWriteOnce`           ->    Volume can be mounted read-write from one node at a time


The key part is `volumeClaimTemplates`. You don't manually create three PVCs. Kubernetes automatically creates one PVC per StatefulSet Pod.

### Step 3: Apply the StatefulSet

```bash 
kubectl apply -f statefulset.yaml
```
Watch the Pods being created in order:

```bash 
kubectl get pods -l app=nginx -w
```
OUTPUT:
![alt text](image-5.png)

OR 
![alt text](image-6.png)

### Step 4: Verify Pod names

```bash
kubectl get pods -l app=nginx
```
OUTPUT:
![alt text](image-4.png)

OR 
![alt text](image-7.png)


- Unlike Deployment Pods, these names are predictable and stable.


### Step 5: Verify PVCs & pv 
```bash 
kubectl get pvc
# oR 

kubectl get pv 
```
OUTPUT:
![alt text](image-3.png)

![alt text](image-8.png)

- All three PVCs are Bound, meaning Kubernetes successfully matched each storage claim to a Persistent Volume.


The naming pattern is:

`<volumeClaimTemplate-name>-<StatefulSet-pod-name>`

So:
- `web-data + web-0 → web-data-web-0`
- `web-data + web-1 → web-data-web-1`
- `web-data + web-2 → web-data-web-2`


If `web-1` is deleted, Kubernetes recreates `web-1` and reconnects it to its existing PVC web-data-web-1, rather than giving it a new identity and new storage claim.

That's the core reason StatefulSets are useful for databases and distributed storage systems.

    
#### Verify: What are the exact pod names and PVC names?


From our terminal output, the exact names are:
Pod names
```bash 
web-0
web-1
web-2
```
PVC names
```
web-data-web-0
web-data-web-1
web-data-web-2
```
Mapping
```
web-0 → web-data-web-0
web-1 → web-data-web-1
web-2 → web-data-web-2
```
All 3 PVCs are `Bound`, each requesting 100Mi of storage.

# Task 4: Stable Network Identity
Repeate Task-02 and Task-03 if Lab is Temp 

### Step-01 DNS resolution
If our Pods are still running, create a temporary BusyBox Pod:

```bash 
kubectl run dns-test --image=busybox:1.36 --restart=Never --command -- sleep 3600
```

wait unit it running 
```bash 
kubectl get pod dns-test
```
OUTPUT :
![alt text](image-9.png)

#### Resolve `web-0`
```bash 
kubectl exec dns-test -- nslookup web-0.nginx-headless.default.svc.cluster.local
```

#### Resolve web-1
```bash 
kubectl exec dns-test -- nslookup web-1.nginx-headless.default.svc.cluster.local
```
#### Resolve web-2
```bash 
kubectl exec dns-test -- nslookup web-2.nginx-headless.default.svc.cluster.local
```
OUTPUT:
![alt text](image-10.png)

### Step 3: Compare the IPs
nslookup results:

```
Pod	  DNS-resolved IP	Actual Pod IP	  Match
web-0	10.22.0.11	     10.22.0.11	        ✅
web-1	10.22.0.13	     10.22.0.13	        ✅
web-2	10.22.0.15	     10.22.0.15	        ✅

```

All three DNS resolutions match the Pod IPs shown by `kubectl get pods -o wide`.

####  What we proved

When you queried:
```bash 
nslookup web-0.nginx-headless.default.svc.cluster.local
```
Kubernetes DNS resolved the hostname directly to:
```bash 
10.22.0.11
```
Likewise:
- `web-1.nginx-headless.default.svc.cluster.local → 10.22.0.13`
- `web-2.nginx-headless.default.svc.cluster.local → 10.22.0.15`

This is the behavior of a Headless Service combined with a StatefulSet.

Even if `web-1` is deleted and recreated, its StatefulSet identity remains web-1. Its Pod IP may change, but its DNS name remains the same.

**Important distinction:** Stable DNS name does not mean stable IP address. StatefulSets guarantee stable identity, not a permanently fixed Pod IP.

#### Interview-ready answer

A StatefulSet provides stable network identities to its Pods through a Headless Service. Each Pod gets a predictable hostname based on its ordinal and the Service name. I verified this using nslookup, and the resolved IPs matched the actual Pod IPs. Even if a Pod is recreated and its IP changes, its DNS identity remains consistent.

# Task 5: Stable Storage — Data Survives Pod Deletion

This task proves one of the most important StatefulSet behaviors: **when a Pod is deleted and recreated, it reconnects to its existing PVC, so its data survives.**

we already have: 
- Sataefulset `web`
- Pod `web-0`
- pvc `web-data-web-0`
- persistance storage mounted at  `/usr/share/nginx/html`

### Step 1: Write data to `web-0`
Run:

```bash 
kubectl exec web-0 -- sh -c "echo 'Data from web-0' > /usr/share/nginx/html/index.html"
```

verify the files:
```bash 
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```
OUPUT:
![alt text](image-11.png)

### Step 2: Delete `web-0`

```bash 
kubectl delete pod web-0
```

The StatefulSet controller will automatically recreate it with the same name, `web-0`.

watch it to come back 
```bash 
kubectl get pods -w
```
Wait until `web-0` is Running and `1/1` Ready.

OUTPUT:
![alt text](image-12.png)

### Step 3: Verify the data survived
Run:
```bash 
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```

OUTPUT:
![alt text](image-13.png)

If the data is identical, it proves that the recreated Pod reattached to its existing PVC, rather than starting with a fresh volume.

```bash 
What happened behind the scenes?

# Before deletion

web-0 → web-data-web-0 → Persistent Volume (data stored)

Pod deleted

web-0 is removed, but its PVC and PV remain.

# After recreation

New web-0 → same web-data-web-0 PVC → original data
```

- Impt -> I verified StatefulSet storage persistence by writing data to `web-0`, deleting the Pod, and allowing the StatefulSet controller to recreate it. The Pod came back with the same identity and the original data was still present. This confirmed that the Pod reattached to its existing PVC rather than receiving a new empty volume.


#### Verify: Is the data identical after pod recreation?

Yes, the data is identical after Pod recreation. ✅

our verification command:
```bash 
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html
```
Since this is the same data we wrote before deleting `web-0`, it confirms that the recreated Pod reattached to its existing PVC (web-data-web-0) and the data persisted.

**Conclusion:** Pod deletion does not delete the StatefulSet's PVC, so the data survives Pod recreation.

# Task 6: Ordered Scaling

This task demonstrates two important StatefulSet behaviors: **ordered scaling and PVC retention when scaling down.**

### Step 1 — Scale up from 3 to 5

Run:
```bash 
kubectl scale statefulset web --replicas=5
```
Watch the Pods:
```bash 
kubectl get pods -w 
```
OUTPUT:
![alt text](image-14.png)

we can  observe the new Pods being created in order:
`web-3` → `web-4`

Kubernetes normally waits for `web-3` to become Ready before creating `web-4` because StatefulSets use ordered creation by default (`OrderedReady`).

### Step 2 — Scale down from 5 to 3

Run:
```bash 
kubectl scale statefulset web --replicas=3
```
Watch the Pods terminate:

```bash 
kubectl get pods -w
```
OUTPUT:
![alt text](image-15.png)
The StatefulSet removes them in reverse ordinal order:

`web-4 → web-3`

### Step 3 — Check the PVCs
Run 
```bash 
kubectl get pvc
```
OUTPUT:

![alt text](image-16.png)

should still see 5 PVCs, even though only 3 Pods are running.


**Important:** Scaling a StatefulSet down deletes the Pods, but by default it does not delete their associated PVCs. This preserves the storage and data in case you scale up again.

#### Verify: After scaling down, how many PVCs exist?
After scaling the StatefulSet from 5 replicas back down to 3:
- Running Pods: 3 (web-0, web-1, web-2)
- PVCs retained: 5 (web-data-web-0 through web-data-web-4)

```
PVC	             Status  Storage
web-data-web-0	 Bound	 100Mi
web-data-web-1	 Bound	 100Mi
web-data-web-2	 Bound 	 100Mi
web-data-web-3	 Bound	 100Mi
web-data-web-4	 Bound	 100Mi
```

#### Why are 5 PVCs retained when only 3 Pods are running?

When a StatefulSet scales down, Kubernetes deletes the higher-ordinal Pods first (web-4, then web-3), but it retains their PVCs by default.

This ensures that if the StatefulSet is scaled back up, the recreated Pods can reuse their previous storage and potentially recover their existing data.

# Task 7: Clean Up — StatefulSet

This task demonstrates an important safety feature of StatefulSets: **deleting a StatefulSet does not automatically delete its PVCs by default.**


### Step 1: Delete the StatefulSet

```bash 
kubectl delete statefulset web
```
### Step 2: Delete the Headless Service
```bash 
kubectl delete service nginx-headless
```
OUTPUT:
![alt text](image-17.png)

### Step 3: Check whether PVCs still exist

```bash 
kubectl get pvc
```
OUTPUT:

![alt text](image-18.png)

The Pods will be deleted, but the PVCs remain.

```bash 
controlplane ~ ➜  kubectl get pods 
No resources found in default namespace.

controlplane ~ ➜  
```

### Step 4: Delete the PVCs manually
Once we have confirmed they are still present, delete them:

```bash 
kubectl delete pvc --all
```
Verify:
```bash 
kubectl get pvc
```
OUTPUT:
![alt text](image-19.png)

#### Verify — Answer

#### Were PVCs automatically deleted with the StatefulSet?

- No. When I deleted the StatefulSet and Headless Service, the Pods were terminated, but the PVCs remained. StatefulSets retain their PVCs by default to protect persistent data from accidental deletion. I had to delete the PVCs manually to remove the storage claims.

#### Key takeaway
**Deleting a StatefulSet ≠ deleting its persistent data.**

This safety behavior allows you to delete or recreate the StatefulSet without automatically losing the data stored in its PVCs. Note that the StatefulSet PVC retention policy can be configured, but the default behavior is to retain them.



**Interview ready -> StatefulSets provide stable identities and persistent storage for stateful workloads. Unlike Deployments, StatefulSets maintain predictable Pod names and dedicated storage. By default, PVCs are retained even when the StatefulSet is deleted or scaled down, protecting data from accidental loss.**




