# Shared configuration

## extraction.json

Selects the game sheets and text columns that CorpusExtractor extracts.
PackBuilder and CorpusValidator read the same file. Do not copy it into a language pack.

```json
{
  "sheets": {
    "flat/Addon": [0],
    "flat/TextCommand": [7,8,9],
    "quest/*": [1]
  },
  "exclude": [
    "quest/*/Tst*"
  ],
  "keepEmpty": {
    "flat/TextCommand": { "columns": [8,9], "when": [5] }
  }
}
```

Keys are corpus paths without `.json`. A flat sheet is `flat/<Sheet>`. Other sheets use the game path.
`*` matches any characters, `/` included. Do not use it in the first path segment.

### sheets

The value lists the approved text columns. Column indexes start at 0.
Do not approve identifiers, lookup fields or file paths.
Write each flat sheet name in full, without `*`.
An exact name has priority over a pattern. Patterns that match the same sheet must have the same columns.
A cell is extracted when EN, FR, DE or JA has text. Only `""` is empty.

### exclude

Sheets that are not extracted. `*` is permitted, also under `flat/`.
An exclusion has priority over `sheets`. Do not write the same exact name in both.
Exclude a sheet when it has no translatable text. To exclude one row, use `excluded-rows.json`.

### keepEmpty

Extracts the `columns` of a flat sheet when they are empty in EN, FR, DE and JA.
The row must have text in a `when` column. The `when` columns are not extracted.
`columns` must be approved in `sheets`.
Use it when a language pack can add text that the official languages do not have, for example command aliases.

### Checks

Source sync stops when:

- a pattern or an exclusion matches no game sheet;
- a game sheet has text and is not in `sheets` or `exclude`.

## gender-overrides.json

Manual gender corrections shared by all language packs. CorpusExtractor applies them to source
rows. CorpusValidator checks their format and the resulting source values.

```json
{
  "characterOverride": {
    "MOGZIN": {"gender":"male","why":"French dialogue uses seul for Mogzin."}
  },
  "textOverride": {
    "BNpcName#10029": {"gender":"female","why":"French uses soldate."},
    "ENpcResident#1020816": {"gender":"female","why":"French uses artisane vira."},
    "quest/002/SubWil032_00224#TEXT_SUBWIL032_00224_KIKIPU_003": {"gender":"unknown","why":"The letter addresses Kikipu. It does not identify the writer."}
  }
}
```

| Field | Meaning |
|---|---|
| `characterOverride` | Speaker gender corrections keyed by normalized character name, uppercase letters and digits only. |
| `textOverride` | NPC gender corrections keyed by sheet row, or speaker gender corrections keyed by exact dialogue `gameKey`. |
| `gender` | `male`, `female`, `unknown` or `n/a`. |
| `why` | Required text or game-data evidence for the correction. |

`BNpcName#<row>` and `ENpcResident#<row>` correct `gender` on every extracted column of that row.
Do not include a column suffix. Other keys correct `speakerGender` only when `speakerKind` is `character`.
A dialogue correction takes precedence over the character correction and automatic speaker resolution.
These values identify the character's gender, not the grammatical gender of a translated noun.

`unknown` removes an unsupported inference. `n/a` means gender does not apply.
Removing an override permits automatic resolution to assign a gender again.
Keep one correction per line. Use the source text and context as evidence; do not infer the speaker from an addressee.

## excluded-rows.json

Source exclusions shared by all language packs.

### Structure

```json
{
  "exclusion_groups": [
    {
      "why": "Development placeholder.",
      "rows": [
        {"gameKey":"NotebookDivision#40","hash":"CDBD155512EF77BD"}
      ]
    }
  ]
}
```

Each group requires `why` and `rows`. Each row requires its exact source `gameKey` and `hash`.
Copy the hash from the corpus. An exclusion applies only while its hash matches the current source row.
A row must be in a sheet and column that `extraction.json` extracts. To exclude a full sheet, use `exclude` in `extraction.json`.
`_comment` can state file-level restrictions.

### How to add an exclusion

1. Confirm that the row must be excluded for every language pack. Use pack exclusions for a pack-specific decision.
2. Copy the exact `gameKey` and current `hash` from the source corpus into a group's `rows`.
3. State the reason in the group's `why`. Group rows only when the same reason applies.
4. Check JSON syntax and duplicate rows. Do not invent a hash or retain an exclusion after its source changes without review.
