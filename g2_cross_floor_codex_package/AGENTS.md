# AGENTS.md

## Read these files first
1. docs/00_master_spec.md
2. docs/11_package_file_level_playbook.md
3. docs/12_interface_definition_master_table.md
4. docs/13_stage_acceptance_and_diagnostic_tree.md
5. docs/14_open_source_repository_mapping.md

## Project identity
- Project: G2 Cross-Floor Mobile Manipulation Unified System
- World base: MANSION only
- Robot: G2_omnipicker only
- Operation source: AgiBot VLA / sim-evaluation, integrated through workcells only

## Hard constraints
- Do not introduce a second standalone VLA world.
- Decompose AgiBot operation scenes into reusable workcells and embed them into MANSION.
- Do not skip Phase 0 asset audit.
- Do not implement cross-floor mission logic before single-floor navigation passes acceptance.
- FAST-LIVO2 is a later localization upgrade, not a Phase 1 dependency.
- Keep external interfaces stable according to docs/12_interface_definition_master_table.md.

## Implementation order
1. Phase 0: asset audit and workcell extraction
2. Phase 1: unified world assembly
3. Phase 2: single-floor minimal Nav2 loop
4. Phase 3: enhanced navigation with Smac + MPPI + Collision Monitor
5. Phase 4: nvblox integration
6. Phase 5: FAST-LIVO2 localization replacement
7. Phase 6: manipulation bridge integration
8. Phase 7: cross-floor mission orchestration
9. Phase 8: acceptance and delivery

## For every completed phase, report
- Added files
- Changed files
- Run commands
- Verification commands
- Known issues
- Next-stage risks

## Documentation discipline
- Update docs when interfaces, params, or phase procedures change.
- Do not rename external topics/actions/services/frames without updating docs/12_interface_definition_master_table.md.
- Record failures in docs/16_known_issues.md and link them to the acceptance/diagnostic tree.


## Open-source integration rule
- Follow docs/14_open_source_repository_mapping.md before adding any external repository.
- Prefer reference -> wrapper -> vendor -> patch in that order.
