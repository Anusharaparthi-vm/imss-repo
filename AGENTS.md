# IMS DDD documentation rules

- Use the existing matching skill in `.agents/skills/` for each requested DDD sheet. Do not copy or recreate skill instructions.
- Work on one requested sheet at a time. Do not do bulk repository analysis unless asked.
- If a workbook task does not name the exact workbook path, ask the user for it before opening or editing a workbook.
- Support repository findings with code paths and relevant classes, methods, or functions. Do not guess. Use `Unknown` for unavailable facts and add a clear question when confirmation is needed.
- Preserve the workbook's structure, columns, IDs, formatting, dropdowns, formulas, and prefilled information.
- Before entering data, map every actual column header to the kind of value it expects. Put each value in the correct column; for example, a Source column that asks for evidence must contain file paths, not a generic status label.
- Fill every column from its own evidence. Do not copy one provenance or Unknown value across fields that have separate meanings. Check the saved cells against the headers one column at a time.
- Keep record IDs unique and separate from approval/agreement fields. Follow the relevant sheet skill for how to assign new IDs; never treat an ID as proof of SME approval.
- Do not modify application source code while documenting the repository.
- After every requested sheet update, validate it in a read-only pass. Check completeness, evidence, unsupported assumptions, IDs, and relevant cross-sheet references. Report issues without changing the workbook during validation.
- Keep project documentation and skills in simple English.
