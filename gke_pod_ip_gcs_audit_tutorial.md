# Preserving GKE Pod IP Identity in GCS Cloud Audit Logs

This tutorial provides a step-by-step guide to verify whether Google Kubernetes Engine (GKE) logs the Node IP or the Pod IP in Google Cloud Storage (GCS) Cloud Audit Logs. 

By default, GKE masquerades (Source NAT) Pod traffic heading to public IP destinations, which hides the Pod's actual IP behind the Node's IP in audit logs. This guide walks you through configuring the GKE IP Masquerade Agent to bypass masquerading for GCS, preserving the Pod IP identity.

---

## Architecture Overview

```mermaid
graph TD
    subgraph "Default Behavior (Masqueraded)"
        PodA["Pod (e.g., 10.8.0.14)"] -->|Traffic| NodeA["GKE Node (e.g., 34.63.131.40)"]
        NodeA -->|Source NAT| GCSA["GCS API (storage.googleapis.com)"]
        GCSA -->|Audit Log| LogA["Caller IP = Node IP (34.63.131.40)"]
    end
    
    subgraph "Preserved Behavior (Bypassed)"
        PodB["Pod (e.g., 10.8.0.14)"] -->|No NAT| PGA["Private Google Access (199.36.153.8/30)"]
        PGA --> GCSB["GCS API"]
        GCSB -->|Audit Log| LogB["Caller IP = Pod IP (10.8.0.14)"]
    end

    style LogA fill:#f9f,stroke:#333,stroke-width:2px
    style LogB fill:#bbf,stroke:#333,stroke-width:2px
```

---

## Prerequisites

Before beginning, ensure the following steps are completed in your GCP Project:

1. **Enable GCS Data Access Logs**:
   - Go to **IAM & Admin** > **Audit Logs** in the Google Cloud Console.
   - Find the **Google Cloud Storage** (storage.googleapis.com) service.
   - Check the boxes for **Admin Read**, **Data Read**, and **Data Write**, then click **Save**.
2. **Create a GCS Bucket**:
   - Create a test bucket in the same project/location (e.g., `gs://ip-test-dambor`).
3. **IAM Permissions**:
   - Ensure your GKE Nodes (or Workload Identity Service Account) have the **Storage Object Viewer** (`roles/storage.objectViewer`) role on the bucket.

---

## Step 1: Enable Private Google Access (PGA)

Private Google Access allows GKE Pods without public IP addresses to reach Google APIs and services privately. This is essential because we will route non-masqueraded traffic through Private Google Access IP ranges.

Run the following command in your terminal:

```bash
gcloud compute networks subnets update [YOUR_SUBNET_NAME] \
    --region=[YOUR_REGION] \
    --enable-private-ip-google-access
```

---

## Step 2: Deploy the IP Masquerade Agent

If your GKE Standard cluster does not have the `ip-masq-agent` running, deploy it as a `DaemonSet`. This agent runs on every GKE node and configures `iptables` rules based on a ConfigMap.

Create a file named `ip-masq-agent-ds.yaml`:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ip-masq-agent
  namespace: kube-system
spec:
  selector:
    matchLabels:
      k8s-app: ip-masq-agent
  template:
    metadata:
      labels:
        k8s-app: ip-masq-agent
    spec:
      hostNetwork: true
      containers:
      - name: ip-masq-agent
        image: gke.gcr.io/ip-masq-agent:v2.12.6-gke.15
        args:
        # Standard GKE configuration flags
        - --v=2
        - --logtostderr=false
        - --log_file=/dev/stdout
        - --log_file_max_size=0
        - --masq-chain=IP-MASQ  # CRITICAL: GKE requires the chain to be IP-MASQ
        - --random-fully=false
        securityContext:
          privileged: true
        volumeMounts:
        - name: config
          mountPath: /etc/config
      volumes:
      - name: config
        configMap:
          name: ip-masq-agent
          optional: true
          items:
          - key: config
            path: ip-masq-agent  # Maps the 'config' key to the file the agent expects
```

Apply the DaemonSet to your cluster:

```bash
kubectl apply -f ip-masq-agent-ds.yaml
```

---

## Step 3: Configure Non-Masquerade Ranges

To bypass masquerading, we must instruct the agent which destination IP ranges should retain the original Pod IP. We will target the IP ranges reserved for Private Google Access (`private.googleapis.com` or `restricted.googleapis.com`).

Create a file named `ip-mask-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ip-masq-agent
  namespace: kube-system
data:
  config: |
    nonMasqueradeCIDRs:
      - 199.36.153.8/30  # Private Google Access Range (private.googleapis.com)
      # Uncomment below if you want to bypass NAT for GCS public IP range instead
      # - [GCS_PUBLIC_IP_RANGE/32]
    masqLinkLocal: false
    resyncInterval: 60s
```

> [!IMPORTANT]
> The key in the ConfigMap must be `config`. The DaemonSet volume projection (`items` mapping) will map this key to the `/etc/config/ip-masq-agent` file inside the container where the agent reads it.

Apply the ConfigMap configuration:

```bash
kubectl apply -f ip-mask-config.yaml
```

---

## Step 4: Verify Agent Sync

The `ip-masq-agent` checks the ConfigMap file for changes every 60 seconds (as configured by `resyncInterval`).

1. List the running pods:
   ```bash
   kubectl get pods -n kube-system -l k8s-app=ip-masq-agent
   ```
2. View the logs of one of the agent pods:
   ```bash
   kubectl logs -n kube-system [IP_MASQ_AGENT_POD_NAME]
   ```
3. Look for the successful load entry:
   ```log
   Config file found at "/etc/config/ip-masq-agent"
   Using config: {"nonMasqueradeCIDRs":["199.36.153.8/30"],"cidrLimit":64,...}
   IPv4 masquerading rules: "*nat\n:IP-MASQ - [0:0]\n-A IP-MASQ -d 199.36.153.8/30 -j RETURN...
   ```

---

## Step 5: Execute the Test

Launch a test pod and run a GCS query to trigger an audit log entry.

1. **Start the test pod**:
   ```bash
   kubectl run test-pod --image=google/cloud-sdk:slim --restart=Never -- sleep 3600
   ```
2. **Retrieve the Pod IP** (save this to compare later):
   ```bash
   kubectl get pod test-pod -o jsonpath='{.status.podIP}'
   ```
   *(Example Output: `10.8.0.14`)*
3. **Execute GCS Command**:
   Run a storage listing command inside the pod:
   ```bash
   kubectl exec test-pod -- gcloud storage ls gs://[YOUR_BUCKET_NAME]
   ```

---

## Step 6: Verify in Cloud Logging

Wait approximately 30–60 seconds for GCS Data Access Logs to ingest.

1. In the Google Cloud Console, navigate to **Logging** > **Logs Explorer**.
2. Paste the following query in the query box:
   ```gcl
   resource.type="gcs_bucket"
   log_id("cloudaudit.googleapis.com/data_access")
   protoPayload.resourceName="projects/_/buckets/[YOUR_BUCKET_NAME]"
   ```
   *(Replace `[YOUR_BUCKET_NAME]` with your bucket name, e.g. `ip-test-dambor`)*
3. Expand the most recent log entry.
4. Locate the **`protoPayload.requestMetadata.callerIp`** field.
5. **Success Criteria**: The IP address should match your Pod IP (e.g., `10.8.0.14`) instead of the GKE Node's external IP address.

---

## Tactical vs. Strategic Roadmap

The solution described in this tutorial using `ip-masq-agent` is a **tactical, short-term solution** designed to address the immediate P0 requirement of logging Pod IPs in GCS Audit Logs ("stopping the bleeding").

For the long-term architecture, GKE is introducing a more robust, native feature called **Granular NAT (Egress NAT Policy)**, which is targeted for General Availability (GA) at the end of this year.

### Comparison: Tactical vs. Strategic Approach

| Feature | Tactical: `ip-masq-agent` (Current) | Strategic: Granular NAT / Egress NAT Policy (GA Q4) |
| :--- | :--- | :--- |
| **Objective** | Bypasses NAT for specific destinations on the node itself using custom `iptables` rules. | Directs egress traffic from specific pods/namespaces to dedicated NAT gateways or IP pools. |
| **Complexity** | **Medium**: Requires deploying a custom DaemonSet and maintaining a list of destination CIDRs (e.g., PGA ranges or GCS IPs) in a ConfigMap. | **Low**: Native Kubernetes resource definition (`EgressNATPolicy`) integrated with GKE and Cloud NAT. |
| **Scalability** | **Limited**: Requires maintaining destination IP ranges. If GCS public IP ranges change, the ConfigMap must be updated. | **High**: Policies are defined based on source (namespaces, pods) and routed dynamically without manually managing destination IP lists. |
| **Granularity** | Applies to all pods on the node hitting the configured destination ranges. | Allows fine-grained rules (e.g., NAT only for Namespace A, or use a specific egress IP for Namespace B). |
| **Status** | GA (Standard Kubernetes/GKE capability). | Upcoming GA (End of Year). |

### Recommended Action Plan
1. **Short Term (Immediate)**: Deploy the `ip-masq-agent` configuration detailed in this guide to instantly restore Pod IP visibility in GCS Audit Logs and resolve the current P0 block.
2. **Long Term (Strategic)**: Plan a migration to **Granular NAT / GKE Egress NAT Policy** once it goes GA to eliminate the overhead of maintaining destination CIDRs and gain superior, native policy-driven egress control.
