# Odoo 20 Engineering Log

## 2026-12-07 — Port from 19.0 to 20.0

- **Module:** `flousflow_whatsapp` `20.0.0.0.0`
- **Evidence inspected:** Odoo 20 source at `/Users/mohamedgamal/Desktop/odoo20`; the target branch manifest, Python models/controllers/wizards, XML views/data, OWL assets, security files, tests, and release validator.
- **Decisions:** replaced removed Odoo 19 `ir.model.access`/`ir.rule` security definitions with Odoo 20 `ir.access` permissions and domain restrictions; replaced typed configuration reads/writes with `get_str`/`set_str`; updated release metadata, documentation, and Apps branch reference.
- **Compatibility boundary:** the companion QR/WhatsApp connector remains an external service. Pairing, real camera/audio hardware, production WhatsApp sessions, delivery reliability, and production-scale performance were not exercised locally.
- **Verification:** static Python/XML/manifest checks, release validation, Node audio/phone tests (9 passed), and `git diff --check` passed. A clean Odoo 20 install ran 132 post-tests with 0 failures and 0 errors; an upgrade run covered 130 module tests with 0 failures and 0 errors. The legacy `.mjs` helpers are kept as standalone Node tests; the Odoo 20 unit-test asset bundle is not enabled because Owl 3 requires a separate migration of the old Hoot component harness.
