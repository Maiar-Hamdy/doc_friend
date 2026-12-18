# Network, Security, Remote Access and In-App Technical Support

**Accountable owner:** Yousef Hesham  
**Backend/control-plane implementation:** Emad  
**Flutter/platform implementation:** Ayman Mossad  
**Product UI integration:** Shahanda Ashraf  
**Local AI runtime/model owner:** Mohamed Nabil, working with Yousef on service/network/resource isolation

## 1. Site baseline and operational objective

Windows Server, i7 generation 11, 32 GB RAM; fifteen LAN Windows computers; approved mobile/remote computers for three individually authorized people. Exact Windows Server edition/version, disk/SSD health/capacity, UPS, router/switch/AP capabilities, subnet, DNS and internet/CGNAT conditions must be inventoried during S0. These facts are not inferred from CPU/RAM or old documents.

All routine supported configuration, diagnostics, device/access administration, logs, backup status and release operations must be initiated and observed through the installed Friend Peanut app's TechnicalSupport workspace. A one-time privileged installer/commissioning process establishes identities, TLS trust, broker, agents and initial connection. An app cannot bootstrap trust from an unreachable unknown server or repair disconnected hardware without another access path.

> **OPERATIONS ENGINEERING NOTICE**  
> Do not implement an unrestricted remote shell disguised as network settings. The app requests typed operations. A separately privileged service validates and applies supported changes, records observed outcomes and rolls back unsafe network changes without depending on the connection being changed. Unsupported hardware/provider/mobile capabilities must be explicit, never simulated.

## 2. Recommended remote methods

| Method | Appropriate use | Recommendation / conditions |
| --- | --- | --- |
| Installed Flutter app over Tailscale | normal remote viewing, edits, approvals and TechnicalSupport tools | preferred for this small site; validate organizational plan, identity/device policy and provider API capability |
| Installed app over directly managed WireGuard | alternative private transport | suitable if Yousef can operate keys, routing, reachable endpoint/CGNAT solution and lifecycle; no assumption of built-in user MFA/admin console |
| RDP over approved VPN | Windows/service recovery and maintenance | separate restricted group, named Windows account, NLA, host firewall and MFA on access boundary; not fifteen daily RDP sessions |
| Public API/DB/RDP port forwarding | general internet reachability | outside the selected design; no public exposure of business services |
| Separate independent client databases | offline financial processing | excluded; introduces conflict-resolution/accounting scope not requested |
| Hardware out-of-band management | recovery while OS/server is off | optional only if actual hardware supports it; i7 designation is not proof |

Tailscale is a private transport with an external control plane and possible encrypted relay path; it is not the database host and does not replace application authentication/authorization. Losing internet/provider access can affect remote administration; it must not disable local app login/business workflows. App Identity and required LAN dependencies remain local.

See [Tailscale RDP](https://tailscale.com/docs/solutions/access-remote-desktops-using-windows-rdp), [device approval](https://tailscale.com/docs/features/access-control/device-management/device-approval) and [Grants](https://tailscale.com/docs/features/access-control/grants). Validate current business licensing/features rather than assuming a personal plan fits.

## 3. LAN and service exposure

1. Reserve server LAN address and a stable internal service name; document subnet, gateway, DNS and certificate subject/renewal.
2. Separate managed business LAN/Wi-Fi, guest access and administration where the actual managed equipment supports it. Phones inside the factory use an explicitly authorized network, not an unrestricted guest subnet.
3. IIS exposes HTTPS to approved LAN/VPN paths; loopback-only Kestrel receives proxy traffic. Enable WebSockets and bounded request/connection limits. Accept forwarded metadata only from configured local proxy.
4. PostgreSQL and Ollama bind to loopback for this one-server topology. Broker IPC is local and ACL-restricted. Endpoint agents use authenticated outbound connections to the central API, with no new universal inbound management port.
5. RDP is allowed only through approved maintenance paths/accounts/devices. Firewall rules explicitly distinguish app-users from maintainers; a VPN device does not receive the entire factory network.
6. Internal DNS and trust assets required for first-time LAN startup work without public internet. Renewal/expiry monitoring is part of operations, not a manual undocumented certificate bypass.

Port policies are implementation defaults verified at commissioning: HTTPS application endpoint; PostgreSQL usually 5432 loopback; Ollama usually 11434 loopback; RDP usually 3389 restricted. Confirm actual configured values. Never expose a port because a default is listed here.

## 4. TechnicalSupport profile and account model

Three access profiles: `BusinessAdmin`, scoped `BusinessUser`, and `TechnicalSupport`. Provision a named support identity using the third profile, with MFA, approved devices and an attributable session. Additional support staff require named accounts, not sharing that identity. This does not change the three-person remote eligibility limit automatically.

TechnicalSupport includes the complete **supported operational** workspace: fleet, network, device enrollment/revocation, VPN policy within provider capabilities, service health/restart, application logs/diagnostics, backup/restore drills, updates and operational audit. Business-read/write rights are separately granted by the owner; it cannot erase audit or rewrite posted history.

Privileged operation permissions include `support.network.plan/apply`, `support.vpn.manage`, `support.devices.manage`, `support.services.restart`, `support.backup.run`, `support.restore.plan/apply`, `support.updates.plan/apply`, `support.logs.read` and `support.diagnostics.export`. Scope by managed asset/deployment. Require recent MFA and a reason for sensitive changes; do not grant this workspace to all app administrators by default.

## 5. Network settings matrix — app-controlled scope

| Setting/tool visible in app | Applies to | Executor / limitation |
| --- | --- | --- |
| approved server endpoint/profile, deployment identity, connection test | Windows/mobile app | signed trusted profile; cannot silently redirect privileged credentials to arbitrary URL |
| DNS name/resolution and TLS chain/expiry diagnostics | registered server/endpoints | fixed-target read diagnostics; no arbitrary scanning/SSRF target |
| NIC IPv4 address/subnet/gateway/DHCP/DNS | server/managed Windows endpoints | allowlisted broker/agent adapter; preview, path impact, snapshot, rollback and version guard |
| app HTTPS binding/certificate activation | server | broker-managed known binding and certificate handle; stage trust/profile before switch |
| app/management firewall rules | registered Windows assets | named product rule group and approved network ranges; not arbitrary policy deletion |
| VPN status, eligible identities, approved devices and grant intent | provider account/site | narrow server-side provider adapter; unsupported API operations explicitly marked |
| VPN device approval/revocation/key lifecycle | provider devices | supported provider API/control; no reusable credentials shown in UI |
| client session/device revoke and remote entitlement | app identity | Backend authorization, immediate session/hub cache invalidation |
| Windows/API/DB/broker/agent service health and controlled restart | known managed service names | allowlist and dependency-aware job; actual state reported after restart |
| application time-sync/clock-drift health | server/endpoints | compare client/server clocks; modifying Windows time policy is privileged adapter capability |
| proxy/connection preferences | app and known server providers | typed allowlisted configuration; preserve core LAN offline operation |
| switch VLAN, AP SSID, router DHCP/routing/firewall | managed network hardware | only after model/API/credentials/rollback capability is inventoried and adapter implemented; otherwise diagnostic/manual commissioning state |
| mobile app profile, permissions and diagnostics | mobile | supported app APIs/OS settings links; cannot promise phone-wide IP/DNS/VPN administration without MDM/OS support |
| backup destinations, retention, health and restore drill | approved storage/site | protected secret handles, target allowlist, capacity and recovery checks |
| signed app/server release rollout and compatibility | registered assets | installer/update adapter and immutable release manifest |

The requirement is a single in-app operational entry point, not a claim that undocumented consumer routers or mobile OS settings expose a programmable API. Capability discovery returns read/write support, reason, required adapter and recovery status per target. Site-specific adapter work is estimated after inventory; it cannot be presented as already delivered.

## 6. Control-plane design

```text
TechnicalSupport Flutter UI
  -> HTTPS operation preview/request + session/device + recent MFA
  -> Application authorization + target/capability/policy/version checks
  -> durable OperationsJob + immutable plan hash + audit
  -> authenticated server-local broker IPC OR enrolled endpoint outbound job channel
  -> broker/agent schema/target/nonce/signature/expiry/local-policy validation
  -> native allowlisted OS/provider adapter
  -> durable steps/observed config/rollback outcome
  -> authorized API query and SignalR progress hint
```

Separate API, broker and endpoint-agent Windows service identities. Grant only required SCM/network/certificate rights. Some OS tasks may require a more privileged broker identity; constrain its IPC ACL, binary/config ownership, executable allowlist and operation parameters accordingly. The normal Flutter process is never permanently elevated.

Use a versioned structured protocol. Prefer native Windows APIs or fixed wrappers with typed validated arguments. Never concatenate user text into shell commands or accept script bodies. Broker binaries/config are signed/ACL-protected; API database access does not grant arbitrary broker execution. A provider credential is held server-side with minimal scopes and exposed only as a protected reference.

For remote endpoints, prove enrolled asset identity, server job origin, nonce and operation authorization through the managed outbound channel. Do not infer authority from a self-reported device name. Key protection can use OS key stores; hardware-backed non-exportable guarantees require separately validated platform capability.

## 7. Transactional network change workflow

1. **Discover:** collect observed configuration/version and adapter capabilities on the selected target.
2. **Plan:** validate IP/subnet/gateway/DNS/ports and known conflicts; classify impact to LAN/VPN/API/TLS and other clients. Produce exact diff, target, policy, rollback profile and plan hash.
3. **Preflight:** verify target/agent health, required rights, local recovery and a trusted new endpoint/profile when changing server identity. Reject impossible/unsupported plans.
4. **Arm recovery:** broker persists the old configuration and confirmation deadline locally before applying. Durable timer/state survives API loss, broker restart and Windows reboot. Operational timeout is configurable and tested.
5. **Apply:** execute only the approved plan; record each observed result. Do not report desired state as applied state.
6. **Probe:** test expected local service reachability and the new management path. Wrong-path cached session is insufficient.
7. **Confirm:** an authorized fresh app probe returns the job/nonce through the expected new path. Broker marks confirmed and retires temporary recovery state according to policy.
8. **Rollback:** if not confirmed or critical probes fail, broker restores the prior supported profile autonomously and reports result after connectivity returns. If rollback itself fails, persist `RecoveryRequired` and provide local rescue instructions.

Only one conflicting configuration job per asset may apply at a time. Reject stale plans with version/plan-hash mismatch. Cancellation before apply is safe; cancellation during apply means a defined rollback workflow, not silently killing a process halfway through network changes.

Never intentionally test risky network changes against the active production path before the lab validates snapshots, NIC selection, gateway/DNS restoration and reboot recovery.

## 8. Fleet application logs and diagnostics

Collect application telemetry from all Windows/mobile app devices, the API, workers, broker and managed endpoint agents. Use one searchable support console with device/session/app version/component/severity/time/trace/resource-safe filters and bounded pages. A trace should link UI submission -> API -> posting/worker -> broker/provider result when applicable.

Required envelope: deploymentId, deviceId, streamId, sequence, sessionId where applicable, appVersion/platform, component, level, eventCode/template, allowlisted properties, traceId, clientOccurredAtUtc, serverReceivedAtUtc. Server identity is authoritative; client fields are validated and untrusted. No password/OTP/token/private-key/connection-string, full invoice, personal unrelated content or AI message content in routine logs.

Client buffering uses an encrypted bounded spool with protected key, contiguous ACK/retry logic, stream sequence dedup, quota and overflow markers. Show missing sequence, dropped count, oldest pending event, last upload and clock drift. Disconnected or powered-off devices cannot supply current logs. Mobile background flush is best effort; app foreground/reconnect flushes pending records. Do not promise live log extraction from a switched-off phone.

Separate stores: authoritative business/security audit; operational service events; untrusted client diagnostics. Support exports are redacted, scoped, audited and expiry-controlled. Audit cannot be erased in the console. Operational retention/quotas are approved settings; high-volume telemetry cannot exhaust the core database disk. No hidden screenshots, keystroke capture, full network packet capture or surveillance tooling is included.

## 9. Security controls and evidence

| Threat | Required control | Proof |
| --- | --- | --- |
| external unauthorized user/device | private VPN + device approval + app RemoteAllowed/current identity + MFA | internal-only user and unapproved/revoked device fail remotely |
| resource ID tampering | server action/scope checks for each source/destination | other warehouse/account/support target returns denial |
| stolen/reused refresh token | protected device key/storage, hashed rotation family and current session checks | family reuse revokes HTTP and hubs |
| support privilege escalation | dedicated permissions, step-up, target allowlists and named audit | BusinessUser cannot run broker job or self-grant support |
| command injection/replay | typed schemas, authenticated IPC, signed request/nonce/expiry and replay store | unknown fields/operation/script/replayed job rejected |
| unsafe network edit | preflight, local durable rollback and independent recovery | loss of connection + process kill + reboot restore prior tested configuration |
| credential/data leakage in logs | allowlist/redaction/quota and protected exports | injected secrets never appear in persisted/central/bundle output |
| malicious update/import | signed manifests/hash, isolated staging and explicit scope | tampered package and duplicate source import fail |
| AI/diagnostics SSRF | fixed provider/registered targets and bounded tools | arbitrary internal/public URL rejected |
| lost device | VPN revoke + app device/session revoke + cache cleanup | previously connected device loses app access and live updates |

Rate limits protect login/recovery, enrollment, telemetry ingestion, AI, exports and privileged jobs, with limits tuned in test. Store logs and protected files under ACLs outside public serving paths. Restrict data/service identities and monitor dependency/secret vulnerabilities. Routine security identity checks must not depend on public internet for LAN access.

Mohamed Nabil installs and configures Ollama/models on the factory server; Yousef verifies supported startup identity, loopback binding, resource limits, file ACLs and outbound download controls. Emad exposes redacted runtime health in TechnicalSupport and Mayar integrates authorized model calls. Model installation is not assigned to the Flutter team or duplicated by Backend developers.

## 10. Backup, recovery and release operations

Inventory SSD/disks and UPS; RAID is not backup. Back up PostgreSQL, attachments, release/configuration metadata and required cryptographic recovery keys using protected destinations, encryption, retention, failure alerts and an offline/off-site copy appropriate to accepted policy. Protect recovery keys separately from the data they decrypt.

RPO/RTO/retention are D-07 decisions. If point-in-time recovery is required, design and test WAL archiving/PITR; nightly dump alone cannot imply a short RPO. Restore first to an isolated target and reconcile stock/finance/source artifacts. Record actual elapsed recovery and newest recovered transaction. A live replacement is a distinct maintenance procedure with a write cutover and rollback plan.

Support app shows backup freshness/failure and restore-drill evidence. A green job status without opening and validating restored data is insufficient. Prevent backup/log/export growth exhausting the DB disk; observe thresholds and reserved capacity.

Release process: signed artifacts -> compatibility/migration preview -> tested backup -> maintenance communication/state -> reviewed migration step -> service/client staged update -> health and business smoke checks -> acceptance or documented recovery. A one-server site has no unconditional zero-downtime guarantee. EF migrations do not run automatically on API startup.

## 11. Site commissioning and remote runbook

1. Inventory and document topology, installed OS, service prerequisites, disks/UPS, local DNS/TLS and physical access/rescue contact.
2. Install signed API/database/broker/agent/client packages under correct service identities; establish one-use BusinessAdmin and named TechnicalSupport accounts.
3. Establish approved local app connection/trust profile and test first startup without internet.
4. Configure organization VPN and approve only the selected people/devices. Restrict app path separately from RDP maintenance. Store provider credentials safely and integrate supported app controls.
5. Test actual remote laptop/phone: VPN -> app enrollment/session/MFA -> permitted business read/write -> immediate result on LAN device. TechnicalSupport sees the correlated logs.
6. Test RDP maintenance with separate permissions and service/VPN unattended startup after reboot; normal app users cannot use it.
7. Revoke a test device/account while connected and prove access/event delivery stops. Test internet failure while LAN business work continues.
8. Run controlled lab network change/rollback, backup restore and signed-update failure drills. Preserve results in the support workspace and release evidence.

## 12. Hard recovery boundary

If Windows/API/network is completely unreachable, no in-app screen can repair it through the broken path. Provide a protected locally accessible rescue tool/profile, documented last-known-good network configuration, verified recovery media and site contact. Out-of-band remote power/control is included only if hardware exists and is commissioned. This boundary is part of honest operational delivery, not a reason to move ordinary settings outside the application.

Yousef's individual package defines sprint tasks and evidence. No project duration, delivery date or deadline is implied by operational timeouts or retention settings.
