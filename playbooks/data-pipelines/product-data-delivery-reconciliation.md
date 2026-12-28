---
title: "Product Data Delivery Reconciliation: Check Files Before Import"
description: "Reconcile a product-data manifest with received files and prior imports. Use a reusable ledger to hold missing files, checksum mismatches and ambiguous resends."
canonical_url: "https://botslave.com/blog/product-data-delivery-reconciliation"
---

# Product Data Delivery Reconciliation: Check Files Before Import

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-11-03T01:08:47.257Z  
> **Full Technical Research:** [Product Data Delivery Reconciliation: Check Files Before Import](https://botslave.com/blog/product-data-delivery-reconciliation)

## Summary

Reconcile a product-data manifest with received files and prior imports. Use a reusable ledger to hold missing files, checksum mismatches and ambiguous resends.

## Operational Checklist & Key Takeaways

- The required partitions and the exact files representing them.
- A stable file ID, distinct from a display filename or temporary download URL.
- The storage object version or receipt reference, where applicable.
- Expected byte size and checksum algorithm, representation and scope.
- Expected record count and whether it excludes a header.
- Format, encoding, compression and parser configuration.

## Architecture & Playbook Outline

- Define the package boundary before comparing files
- Reconcile expected files with the actual receipt
- Check integrity and parsing separately
- Reusable asset: delivery receipt and import-decision ledger
- Labelled synthetic example: a missing partition, mismatch and resend
- Distinguish a resend from a corrected revision
- Decide what may enter staging
- Discuss a bounded delivery workflow
- References

## Reference Snippets & Decision Tables

| Finding | Interpretation | Proposed disposition |
| --- | --- | --- |
| Required file absent | The agreed package is incomplete | Hold; request the missing file or an approved manifest correction |
| Received file absent from manifest | Its purpose and authority are unresolved | Hold package unless an approved isolation rule applies |
| File ID appears more than once in the manifest | Expected identity is ambiguous | Hold; resolve the manifest before matching |
| Multiple received objects claim one file ID | Receipt identity is ambiguous | Hold; compare object versions and sender intent |
| Expected and received file identities match | A candidate match exists | Continue with integrity, parsing and history checks |

```text
PACKAGE HEADER
sender_id / dataset_id:
delivery_id / revision / contract_version:
manifest_version / manifest_reference / frozen_at:
required_partitions / empty_partition_rule:
package_mode: snapshot / append / replacement
partial_staging_policy / approval_reference:
receipt_inventory_reference / checked_at:
handling_owner / retention_deadline:

FILE ROW
file_id / partition_id / expected_or_extra:
expected_object / received_object_version / receipt_id:
expected_bytes / received_bytes:
checksum_algorithm / representation / byte_scope:
expected_checksum / received_checksum:
expected_records_excluding_header / parsed_records:
parser_version / parser_configuration / parse_status:
prior_import_id / prior_import_state / destination:
identity_status / integrity_status / count_status:
disposition / reason / evidence_reference / owner:

PACKAGE DECISION
status: hold / clarification_required / eligible_for_staging
blocking_rows / permitted_staging_scope:
supersedes_revision / replacement_scope / approval_reference:
decision_owner / decision_time / remaining_limits:
```

| File ID | Expected digest label | Received digest label | Expected / parsed records | Previous import evidence |
| --- | --- | --- | --- | --- |
| north | digest-north | No file received | 2 / unknown | No committed import found in the stipulated ledger |
| south | digest-south-original | digest-south-different | 3 / 3 | No committed import found in the stipulated ledger |
| west | digest-west | digest-west | 1 / 1 | Committed staging import `imp-west-demo` for the same delivery, revision and file |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Product Data Delivery Reconciliation: Check Files Before Import](https://botslave.com/blog/product-data-delivery-reconciliation).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
