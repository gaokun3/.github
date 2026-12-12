# Organization documentation

- Keep the profile short. Put cross-project ownership, build order and release checks in MAINTENANCE.md. Link to the owning repository for commands, versions and signing instructions.
- Check the current workflow triggers, scripts and release inputs before describing behavior. Distinguish a built artifact, a published release, a deployed repository and a tested device.
- Keep private projects, credentials, personal data and transient run IDs out of public documentation.
- These instructions cover this documentation repository. Follow the local guidance when working in another checkout.
- Keep the signed package selection in repo/releases.env, the hardware dependency recipe in packages/userspace.json and desktop lists in build. Document the full four-distribution upgrade test separately from the eight-image build.
- Keep English as the default and update Simplified Chinese counterparts together when changing documented behavior.
