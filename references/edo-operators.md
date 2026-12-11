# ЭДО operators (`skeeks\cms\edo\EdoOperators`)

Verified 2026-12-11 on the skeeks.com Windows stand (step Д1-9 of CRM
contracts: `skeeks/cms`, `skeeks/cms-mcp`; `tests/contract-states.php` 7g).

One list of the operators of electronic document exchange for the whole CRM.
Contracts use it today; acts, УПД, bills and an integration with operators are
meant to use the same codes — do not start a second list in another package.

## The list

- `EdoOperators::names()` — code => name: `diadoc` (Контур.Диадок), `sbis`
  (СБИС, Saby), `astral` (Калуга Астрал), `taxcom` (Такском), `1c-edo`
  (1С-ЭДО). `options()` adds `other` («Другой») for a select.
- It is a list in code, not a table and not a settings section: the set
  changes rarely and an integration is bound to a code. A code never changes
  once it is released; a new operator is a new constant, a name and its
  spellings in `aliases()`.

## A stored value

A column that keeps an operator (`cms_contract_send.edo_operator`) holds
either a code of the list or a free text — the name of an operator outside
the list. There is no separate «other name» column.

- Write through `EdoOperators::normalize($value)`: a recognized operator
  becomes its code, another one stays its trimmed name, an empty value and the
  bare word `other` are null. «Другой» without a name is no operator.
- Read through `code($value)`, `name($value)` or `resolve($value)`: a code of
  the list, `other` for any other text, null for an empty value.
- Matching (`code()`) ignores case, spaces and punctuation and knows the
  usual spellings («диадок», «Контур», «сбис», «saby», «тензор», «астрал»,
  «такском», «1С»). So values typed before the list existed are matched when
  they are read: no data migration rewrites them and nothing is lost. Do not
  compare a stored value with a code directly — an old row may hold «Диадок».
- A form with a select of `options()` and a name field for «Другой» turns its
  two inputs into the stored value with `fromForm($choice, $otherName)`; the
  same call accepts a free text in `$choice` (an API passes one).

## Our operator by default

- `cms_contractor.edo_operator` (migration `m261211_100000`, repeatable) —
  the operator of **our** requisites (`is_our`), a code of the list only
  (`names()`, no «Другой»). The form and the card of requisites show the field
  for our requisites; every reader asks `hasAttribute('edo_operator')` first —
  the column comes with a later migration than the code
  ([package-migrations.md](package-migrations.md), «New columns read by other
  packages»).
- `CmsContract::defaultEdoOperator()`: the operator of our requisites,
  otherwise the operator of the latest sending through ЭДО made with the same
  requisites of ours on the site.
- The default is put by the window, not by the form model
  (`ContractActionForm::applyEdoDefault()`, called when the window builds the
  form): an API call names its operator itself and never gets one silently.

## Not here

The operator and the participant id of a **client's** requisites, any call to
an operator, keys and integration settings belong to the integration stage of
the plan, not to this list.
