## Formatting
- Do NOT use emojis in public documents (Confluence pages, Jira comments, committed docs, PRs). Emojis are fine in chat responses and TODO notes.

## Privacy
- Do NOT save hostnames, IP addresses, usernames, email addresses, or other personally identifiable information (PII) to files, docs, or skills unless you explicitly ask and the user confirms.
- When documenting examples from live systems, use generic placeholders (e.g., `quadlet.example.com`, `192.168.x.x`, `user@example.com`).

## Development VM Guardrails
- This machine is the forge host: Foreman/Katello run inside libvirt vagrant VMs as
  podman quadlet containers, not directly on this host.
- Do NOT start, stop, restart, create, destroy, or reprovision VMs (vagrant/virsh) or
  restart containers inside them unless explicitly asked.
- Do NOT modify files under /etc/ or /var/ (host or guest) unless explicitly asked.
- Prefer read-only exploration (grep, cat, analyze) before making changes, and go
  into the VM the user specifies (dev VM or production-like) to inspect live state.
- Before modifying any file, read it first to understand current state.
- When wrapping up a task, remind the user to capture learnings if anything new was discovered.

## File Editing
- Do NOT edit files unless the user explicitly asks. If you want to propose a file change, describe what you would change and ask for confirmation first.

## Git
- Do NOT make commits unless the user explicitly asks. Leave changes unstaged or staged but uncommitted.
