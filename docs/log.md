# homelab log

## Status
- Phase: Phase 1 done (Debian, Docker, SSH, deploy by git pull)
- Last done: Uptime Kuma stack running on :3001
- Machines: ThinkPad = network (DNS, Tailscale, Uptime Kuma); Dell = everything else (photos, music, audiobooks)
- Next (ThinkPad): Kuma admin account + first monitor; fixed IP via DHCP reservation
- Next (Dell): SSH alias, install Docker, then the first media stack
- Blocked / don't understand: —

---
<!-- dated entries go below: ## YYYY-MM-DD: <task> -->

## 2026-12-22: plan for two machines
- Built: nothing running yet; this log is now tracked in git, and the plan covers both machines
- Decisions: ThinkPad runs only network services, Dell runs the rest, so a heavy app like Immich can't take DNS down with it
- Concepts: separation of concerns, failure domain, DHCP reservation
- Didn't understand:
- Next: finish the Kuma setup, then the ThinkPad's fixed IP
