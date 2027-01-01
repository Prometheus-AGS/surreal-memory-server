## Decisions

Share the SDK router and feature selection across all transports. Keep the existing authenticated HTTP entry point. Derive both result encodings from the same scoped operation. Preserve pagination, lean results and the legacy deletion acknowledgement. Treat a dropped response as an unknown outcome until read-back. Do not replay writes in the transport.

## Rollback

Restore the previous root binary and matched manifest and lockfile from fcaa897. No storage migration or consumer revision change is involved.
