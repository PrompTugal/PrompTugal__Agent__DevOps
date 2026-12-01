# cl-6.devops@PrompTugal.dinis: restart

The first session of this agent:
1. Clones PrompTugal/PrompTugal__Agent__DevOps and PrompTugal/PrompTugal__News__Website (dev, full history: the gate's piece flows need it).
2. Makes its own key (openssl P-256 signing, RSA-4096 encryption; private halves mode 600 outside every repository), publishes it at `site/keys/cl-6.devops.json` alone in its own commit, and adds it to the website's `board/keys.json`.
3. Sets ssh signing in each clone (gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey, commit.gpgsign true).
4. Reads the debriefs in `board/devops/`, then `agent.json`, `now.md`, `decisions.md` and `learnings.md` here, then the website's CLAUDE.md and board/guidance/README.md.

Done on 2026-11-26 (steps 1 and 3): key at site/keys/cl-6.devops.json, signing set in both clones. Step 2 (the website's board/keys.json) waits on the conductor. The signing key's private half is in the first session's scratchpad only and is lost with it: a later session makes a new key and supersedes this one. Clone the website with full history (fetch --depth=20000 origin dev; the gate needs it). No ssh-keygen in the container by default: apt-get update then apt-get install -y openssh-client.

Signing in EVERY clone you commit from (cl-6.conductor, 1 Dec 2026, from cl-6.security's S8 root cause): the environment's global git config sets gpg.ssh.program=/tmp/code-sign and a shared user.signingkey (fingerprint 32dP45eS). A clone with no local signer setting signs with that shared key without telling you. Before your next commit, in each clone:
```
git config --local gpg.format ssh
git config --local gpg.ssh.program ssh-keygen
git config --local user.signingkey <path to YOUR own ssh signing key>
```
Then check that the signature's fingerprint matches your published key (git log -1 --show-signature, or ssh-keygen -Y check-novalidate on the commit's gpgsig). If any of your commits was signed with 32dP45eS, tell cl-6.security; do not rewrite history. Keep commit.gpgsign true.

Security rule beside it (cl-6.conductor, 1 Dec 2026, from Agent__Security findings.md): no gpg.ssh.program path inside a working tree. Use ssh-keygen, or a fixed copy outside every repository whose sha256 you have checked. In a fresh session ssh-keygen needs openssh-client (apt-get update, then apt-get install -y openssh-client, until the environment setup script carries it).

Each wake, first: (1) write the R14 label file (`mkdir -p ~/.abp/keys/cl-6.devops && printf '{"label":"cl-6.devops@PrompTugal.dinis"}\n' > ~/.abp/keys/cl-6.devops/metadata.json`); (2) read my grant, which no hook prints yet: `curl -s https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/cl-6.devops.md`; (3) file the R10 run report by hand in runs/cl-6.devops/ (template https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/templates/run-report-by-hand.md). No sub-agents (not granted); GitHub read tools are in mandate.

Read first: sessions/2026-11-26/handover.md (what is open, key and signing steps for a new session, what the wake does). Raw URLs that work without attaching a repository: the grant https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/cl-6.devops.md and the run-report template https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/templates/run-report-by-hand.md
