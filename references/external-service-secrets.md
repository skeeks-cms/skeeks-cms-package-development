# External-service secrets

Shared packages must not store API keys or other reusable credentials in their
database tables. A record may store a stable source name such as
`api_key_param`; the corresponding secret value belongs to project-owned
configuration or the process environment.

When the package already owns an application component, prefer an explicit,
write-only secret map on that component. The project loads real values from its
uncommitted or otherwise protected params source and passes only the required
entries into the component. Domain models resolve the stored source name
through that component instead of depending directly on global
`Yii::$app->params`.

Keep environment lookup as a supported deployment source. A legacy
`Yii::$app->params` fallback may remain during a compatibility period, but new
project integrations should use the owning component. Never expose the secret
map through model attributes, admin forms, debug output, exception messages or
public component getters. Tests should prove that component-provided values are
resolved while the application params array remains free of those secrets.

With Yii Config, the merged parameter group is available as `$params` inside
package configuration. Inject its service-specific entry into a write-only
component setter there. Web, console and a native job worker can then resolve
the same configured component. The application does not need a second copy
of those values in its public `params` property.

Exception: credentials that administrators enter for records created in the UI
(mailbox logins of `skeeks/cms-communication`) cannot live in project params.
Store them encrypted (`Yii::$app->security->encryptByKey`) in a dedicated
column, with the key supplied to the owning component from protected params or
the environment as above. Keep the column out of `fields()`, render password
inputs always empty (an empty value keeps the stored secret), decrypt only in
transport code, and fail closed with a configuration message when the key is
missing or cannot decrypt. `cms-communication/tests/accounts.php` verifies it.

A secret entered in the settings of a package component (one key per site, no
own table): store only the ciphertext in a public settings attribute
(`cms_component_settings`), keep a short HMAC fingerprint beside it to detect a
changed key without decrypting, and read the plain value only in the transport.
When the site may not have a protected key (a solution installed from the
catalog without a configuration change, owner's decision 17.12.2026 for
`skeeks/cms-ceramic3d`): use `params['<package>']['secretKey']` or the
environment first, otherwise derive the key from the site's
`params['request']['cookieValidationKey']` with
`hash_hkdf('sha256', $source, 32, '<package>')` — a separate purpose label,
never the cookie key itself — and refuse the cms-basic default `skeeks` and an
empty value. A ciphertext that no longer decrypts (the cookie key or secret
changed) is a state «ключ нужно ввести заново» in the form and in jobs, not an
exception. The settings page builds the component without configuration; see
component-settings.md, «Instances outside the application component».
Verified by `cms-ceramic3d/tests/sync-stand.php`.
