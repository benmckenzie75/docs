# Docs ↔ Product Feature Map

When a product feature changes, check if the corresponding docs page needs updating.
When a handover doc is written, the docs update should be part of the same workflow.

## Mapping

| Docs Page | Product Source | Last Synced |
|-----------|---------------|-------------|
| `admin-guide/directory-sync.mdx` | Entra sync + `entra-photo-push` edge functions, `.claude/rules/module-directory-sync.md` | 2026-12-18 |
| `admin-guide/google-workspace-sync.mdx` | `google-directory-*` + `google-photo-push` edge functions, `directory_sync_wizard_screen.dart` (Google profile), `docs/integrations/google-workspace-integration.md`, `docs/handovers/GOOGLE_WORKSPACE_HANDOVER.md` (PR #427) | 2026-12-18 |
| `admin-guide/airtable-sync.mdx` | Airtable wizard + webhooks, `.claude/rules/module-directory-sync.md`, `docs/integrations/airtable-integration.md` | 2026-12-01 |
| `admin-guide/wonde-sync.mdx` | `wonde-sync` + `scheduled-wonde-sync` edge functions, `wonde_sync_wizard_screen.dart`, `docs/integrations/wonde-integration.md` | 2026-12-01 |
| `admin-guide/axcelerate-sync.mdx` | `axcelerate-sync` + `axcelerate-push-photos` edge functions, `axcelerate_sync_wizard_screen.dart`, `docs/integrations/axcelerate-integration.md` | 2026-08-24 |
| `admin-guide/hosted-profile-pages.mdx` | `profile_template_editor_screen.dart`, `student_profile_screen.dart`, branding in `organization_settings_screen.dart` | 2026-08-24 |
| `admin-guide/encoding-profiles.mdx` | `encoding_profile_screen.dart`, `docs/card-production/NFC_IMPLEMENTATION_REFERENCE.md`, `docs/card-production/CARD_PRODUCTION_STATUS.md` §2 (per-brand magstripe support), `print_encode_engine/core/chip_match.py` (chip-family guard) | 2026-10-06 |
| `admin-guide/card-printers.mdx` | `org_settings_card_printers_screen.dart`, `local_print_dialog.dart`, `papercut_connection_screen.dart`, `docs/integrations/papercut-integration.md`, `print_encode_engine/drivers/*.py` (`executes_encoding` + `print_confirmation` per brand), `drivers/evolis_cmd.py` `_BLOCKING_WARNINGS` (the printer-fault wording) | 2026-10-06 |
| `admin-guide/automations.mdx` | Card policy: `docs/features/FEAT_LIFECYCLE_POLICY.md` (§3 suspend/revoke table, §10 copy, §16 conditions v2), `widgets/lifecycle/automation_tab.dart`, `condition_row_editor.dart`, `condition_list_editor.dart`, `policy_preview_dialog.dart`, `.claude/rules/module-lifecycle-policy.md`, `_shared/workflow-eval.ts` (operators). Custom rules retired from the UI 25 Oct 2026 | 2026-12-01 |
| `admin-guide/two-factor-authentication.mdx` | `mfa_service.dart`, `mfa_enrollment_screen.dart`, `mfa_challenge_screen.dart` | 2026-08-24 |
| `admin-guide/automated-provisioning.mdx` | SCIM edge function, `.claude/rules/module-scim.md`, `docs/handovers/SCIM_HANDOVER.md` | 2026-12-01 |
| `admin-guide/digital-cards.mdx` | Wallet pass edge functions, `.claude/rules/module-wallet-passes.md` | 2026-12-01 |
| `admin-guide/self-service-photo-upload.mdx` | Self-upload edge functions | 2026-12-01 |
| `admin-guide/plans-and-limits.mdx` | `admin/lib/pricing_config.dart`, `docs/strategy/PRICING_AND_GTM.md` | 2026-12-01 |
| `admin-guide/bulk-photo-upload.mdx` | Bulk upload service, `docs/handovers/BULK_PHOTO_UPLOAD_HANDOVER.md` | 2026-12-01 |
| `admin-guide/reviewing-photos.mdx` | Submissions service, approval RPC, quality-gate verdicts | 2026-12-01 |
| `admin-guide/photo-day.mdx` | `photo_day_screen.dart`, `capture_core` guidance, `docs/features/FEAT_MOBILE_CAPTURE_GUIDANCE.md` | 2026-12-19 |
| `capturer-guide/capturing-photos.mdx` | Capture app (`mobile/lib/screens/`: `camera_capture_screen.dart`, `photo_capture_screen.dart`, `photo_crop_screen.dart`, `person_selection_screen.dart`, `home_screen.dart`, `settings_screen.dart`), `mobile/lib/widgets/app_lock_gate.dart`, `CHANGELOG.md` § `mobile/1.1.0` (PR #402). Describes app 1.1.0+11 | 2026-12-19 |
| `admin-guide/standardising-photos.mdx` | `standardise-submission` + `queue-standardise-jobs` edge functions, `capture-quality-engine/`, `docs/features/FEAT_CAPTURE_QUALITY_ENGINE.md` | 2026-12-01 |
| `admin-guide/saving-changes-to-master-list.mdx` | Master list updates engine (`get_session_master_updates`, `apply_session_master_updates`), change history, `.claude/rules/module-sessions.md` § Master List Updates | 2026-12-01 |
| `admin-guide/creating-a-session.mdx` | Capture creation flow (`capture_create_screen.dart`, `models/capture_draft.dart`), `screens/session_detail/`, `.claude/rules/module-sessions.md` | 2026-12-01 |
| `admin-guide/session-templates.mdx` | `save_template_dialog.dart`, `session_template_detail_screen.dart` | 2026-12-01 |
| `admin-guide/importing-csv.mdx` | CSV import service | 2026-12-01 |
| `admin-guide/managing-master-lists.mdx` | Master list service | 2026-12-01 |
| `admin-guide/creating-card-templates.mdx` | Card design service | 2026-12-01 |
| `admin-guide/printing-id-cards.mdx` | Print engine, local print service | 2026-12-01 |
| `admin-guide/person-erasure.mdx` | `erase-person` edge function, erasure RPC | 2026-12-01 |
| `admin-guide/audit-logs.mdx` | `log_audit_event()` RPC | 2026-12-01 |
| `admin-guide/data-sessions.mdx` | Data session workflow | 2026-12-01 |
| `admin-guide/inviting-team-members.mdx` | `invite-user` edge function, user management service | 2026-12-01 |
| `admin-guide/organisation-settings.mdx` | Org settings, coordinator permissions (defaults: `_coordinatorPermissionDefaults` in `role_utils.dart`), capture defaults (AI capture assist, auto-standardise, backdrop library) | 2026-12-01 |
| `admin-guide/billing.mdx` | Stripe webhook, billing service | Unknown |
| `admin-guide/exporting.mdx` | `session_export_dialog.dart`, `widgets/session_export_form.dart`, `export_service.dart`, `utils/export_filename.dart` | 2026-12-01 |
| `admin-guide/dashboard.mdx` | Home screen (`home_screen.dart`), What Needs Attention inbox | 2026-12-01 |
| `admin-guide/analytics.mdx` | Analytics screen | 2026-12-01 |
| `getting-started/quick-start.mdx` | Master list creation, Capture creation flow | 2026-12-01 |
| `getting-started/key-concepts.mdx` | `docs/DATA_FLOW_ARCHITECTURE.md`, `.claude/rules/module-sessions.md` | 2026-12-01 |

## "Unknown" = not yet audited

Run a docs review pass to fill in the "Last Synced" dates and flag any pages that have drifted.
