# Known Issues — laravel-btyd

_Last checked: 2026-08-02_

## Failing tests

No failing tests. `vendor/bin/pest -p` reports **28 passed** (68 assertions).

## Style / static-analysis debt

- `vendor/bin/pint --test` passes clean — no style fixes needed.
- `vendor/bin/rector --dry-run` reports **7 files** with pending refactors, predominantly `AddOverrideAttributeToOverriddenMethodsRector` (missing `#[\Override]` attribute on overridden methods, e.g. in test `TestCase::setUp()`/`config()->set('database.default', 'testing')` boot code). Run `composer refacto` to apply.
- PHPStan (`level: max`) reports **63 errors**. `phpstan-baseline.neon` exists but is **empty (0 lines)**, so all 63 errors are live/unbaselined. Notable clusters:
  - `where()`/static query calls in `src/Models/BtydParam.php` passed string column names PHPStan can't verify as model properties (e.g. `fitted_at`, `model`).
  - `src/NelderMeadOptimizer.php` has un-typed iterable properties/params (`$x0` as bare `array`) and 7 "Trying to invoke mixed but it's not a callable" errors (lines 27, 33, 63, 71, 90, 97, 108) — the optimizer accepts a callback parameter typed loosely enough that PHPStan can't confirm it's callable before invocation.

## TODO / FIXME markers

None found (`grep -rn "TODO\|FIXME" --include="*.php" src/ config/ database/` — no matches).

## Open GitHub issues

Not checked — the `gh` CLI is not installed in this environment.
