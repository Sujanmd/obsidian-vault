- **Added Auto-Derivation & Defaults:**
    
    - Extracted `x-planner-amg-id` automatically via regex (`^amg\d+`) from `x-planner-channel-id` (e.g., `amg09105c1776` → `amg09105`).
        
    - Defaulted `x-service-id` to `"planner"` and sent `x-planner-amg-id` on **both** `/api/playlists/id` and `/api/playlists/<id>` (required when using M2M tokens instead of user browser JWTs).
        
- **Added Multi-Source OAuth Credential Discovery (`resolve_oauth_creds`):**
    
    - **Priority 1 (Env / `.env`):** Checks `AUTH_CLIENT_ID` and `AUTH_CLIENT_SECRET` in the shell environment or a local `.env` file (`load_dotenv()`).
        
    - **Priority 2 (In-Cluster Kubernetes API):** If running inside a pod (`/var/run/secrets/kubernetes.io/serviceaccount` exists), queries `https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT/api/v1/namespaces/default/secrets/planner-svc-secrets` using the pod's mounted ServiceAccount token.
        
    - **Priority 3 (Local `kubectl`):** When running on your laptop, runs `kubectl --context an3-integration.kube.int.amagi.com -n default get secret planner-svc-secrets -o json` in the background.
        
- **Prioritized Org-Authorized M2M Credentials (`_extract_creds_from_secret_data`):** Decodes `AUTH0_CLIENT_ID` and `AUTH0_CLIENT_SECRET` ahead of `CLIENT_CREDENTIALS_CLIENT_ID` so the minted token carries organization-level RBAC access (`amg09105`).
    

### 2. How It Gets the Auth Token Directly

The Kubernetes secret `default/planner-svc-secrets` stores long-lived OAuth **client credentials** rather than a pre-made Planner JWT, so the script mints a fresh token on every run in two steps:

1. **Resolves Client Credentials:** Pulls `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`, and `AUTH0_AUDIENCE` (`[https://amagi.fabric-dev.com](https://amagi.fabric-dev.com)`) from environment variables, `.env`, or `default/planner-svc-secrets`.
    
2. **Exchanges Them via OAuth 2.0 `client_credentials` (`fetch_oauth_token`):** Sends an HTTPS `POST` request with `Content-Type: application/json` to `[https://authserver-non-prod.iota.amagi.tv/oauth/token](https://authserver-non-prod.iota.amagi.tv/oauth/token)` containing:
    
    JSON
    
    ```
    {
      "client_id": "<AUTH0_CLIENT_ID>",
      "client_secret": "<AUTH0_CLIENT_SECRET>",
      "audience": "https://amagi.fabric-dev.com",
      "grant_type": "client_credentials"
    }
    ```
    
    The Auth0/Iota authorization server validates those credentials and returns a JSON response with a fresh `"access_token"`, which the script immediately attaches as `Authorization: Bearer <access_token>` to fetch the published playlist ID and full `playlist.json`.

![[Attachments/Pasted image 20261207100923.png]] 
This validation run shows **strong schedule alignment (`ON-TIME (+0ms)`) across all 69 aired items** over the 24-hour window (`2026-12-04 11:50:40 IST` through `2026-12-05 11:49:58 IST`), along with recurring mid-item slate episodes.

### Breakdown of the Slate Episodes (47 Episodes, `02:49:33` Total)

The 47 slate episodes fall into two distinct categories in the Assembler logs:

- **1. Top-of-the-Hour `starvation_onset` Slating (Actual Content Interruptions — `02:49:33`):**
    
    - Occurred consistently right around the **top of every hour** (`11:59:58`, `14:00:00`, `15:59:28`, `16:59:28`, `17:59:24`, `18:59:30`, `19:59:56`, `20:59:56`, `21:59:28`, `22:59:10`, `23:59:28`, `01:59:24`, `03:59:26`, `05:59:28`, `08:59:25`, `10:59:27 IST`).
        
    - Both video and audio lanes (`lane=video`, `lane=audio_0`) entered slate due to upstream media buffer starvation (`starvation_onset`)—for example, `00:11:59` on item #2, `00:17:05` on item #8, and `00:19:48` on item #34—before resuming content on time for subsequent items.
        
- **2. Zero-Duration `gap_slate (interior_hole)` Markers (`00:00:00`):**
    
    - Appeared repeatedly at the exact end boundary of `Edible School Supplies...` and `Smart School Hacks...` (e.g., `12:33:17..12:33:17`, `13:15:05..13:15:05`).
        
    - Because the logged duration is `00:00:00` and the next asset started at `+0ms`, these represent sub-millisecond/micro-boundary plan gaps (`interior_hole`) between rows rather than visible on-air slate.


# This is how it is working now
Flow:

1. Checks http://localhost:24080 first (works directly if running inside the planner3-api pod

or if a port-forward is already active).

2. If localhost:24080 is not listening:

- Inside another Kubernetes pod (e.g. aw-compass-toolbox): notifies that it is not in the

planner3-api pod and connects via cluster DNS (http://planner3-api-cluster-ip.amaginow.svc.cluster.local:80).

- Outside the cluster (local laptop): notifies and starts a temporary background

'kubectl port-forward svc/planner3-api-cluster-ip 24080:80' tunnel.


check for other assembler running
read the new logs once again in detail

**now we are checking using lane monitoring**
### How `lane_monitor.*` Validation Works

- **Records Queried (`lane_monitor.*`):** Queries `lane_monitor.asset_start` (with `item_uuid`, `air_start_ns`, `lane`, `element`), `lane_monitor.asset_end` (the reference-lane `INFO` record kept alive even under high asset log rates per §12.6, carrying `item_uuid`, `air_start_ns`, `air_end_ns`, `outcome`, `run_ranges`), `lane_monitor.slate_start` / `lane_monitor.slate_end` (when `prplanemonitor` observes slate arriving at the muxer input), and `lane_monitor.heartbeat` (liveness fallback).
    
- **Clock-Free Element Compliance (Rule P-15 & N-8):** Because `prplanemonitor` is a clock-free streaming element, all air timestamps (`air_start_ns`, `air_end_ns`) come from stream events and carry `lane` (source lane name) + `element` (element instance name).
    
- **Direct `item_uuid` Join:** Unlike `source.row_push_start`, `lane_monitor.asset_start` and `lane_monitor.asset_end` carry `item_uuid` directly alongside the air timestamps—eliminating the two-hop `row_start_ns` join and verifying what actually reached the muxer input.
    
- **Timeout Protection:** Includes the `timeout=15` guard on `kubectl` calls so credential or pod lookup never hangs silently.

```
LogQL: {namespace="prp-channels",pod=~"amg09105c1776.*"} |~ "lane_monitor\\.(?:asset_start|asset_end|slate_start|slate_end|heartbeat)"
```

https://prod_push.intgnow3.secure.amagi.tv/boat/linear-tv/schedule/amg09105c1784