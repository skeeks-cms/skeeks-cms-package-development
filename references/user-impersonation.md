# «Войти как пользователь» (impersonation)

`skeeks/cms` owns `components\Impersonation` (component `impersonation`,
bootstrapped in web), `controllers\ImpersonateController` (`/cms/impersonate`),
`controllers\traits\ImpersonateActions` and `CmsUserImpersonation`
(migration m261129_100000). Do not build a second "login as" in a project or
cabinet package; `/site?id=` of a local stand is a separate project-only gate.

## Contract

- Permission `cms/impersonate` (role `admin`; `root` gets it from rbac/init).
  `canImpersonate($admin, $target)` refuses: self, inactive users, another
  site, roles root/admin or holders of `cms/impersonate`,
  `cms.admin-role-access`, `cms.root`, and any target whose
  `getPermissionsByUser()` is not a subset of the administrator's.
- A link: `issue()` stores only sha256 of a 48-char token, 5 minutes, bound to
  administrator and target. The token travels in the URL fragment; the GET page
  never spends it (link previews), its button POSTs it. `consume()` marks the
  row used with `updateAll(... used_at IS NULL) === 1`, rechecks rights, then
  `SessionUser::loginImpersonated()`.
- The login is a `cms_user_session` row with `impersonator_id`, fixed lifetime
  (1 hour, no idle extension), duration 0 (no remember-me cookie). It requires
  `trackSessions`; there is no unmarked fallback. Everything else reads that
  server-side row (`impersonation->currentSession()`), never a cookie or a
  PHP-session flag. `SessionUser::getCurrentSession()` is memoized per request.
- Every minute of the login the administrator is rechecked; lost rights end it.
- Limits, both layers: `deniedRoutes` (fnmatch over `Action::$uniqueId`:
  passwords, OAuth authorize/register, delete user, 2FA patterns; packages and
  sites append) and class-level model events: `User` protected attributes
  (`password_hash`, `auth_key`, `password_reset_token`) and delete,
  `CmsUserEmail`/`CmsUserPhone` of the target. A new sensitive screen adds its
  route; a new credential table adds a model guard.
- The target's `logged_at`/`last_activity_at`/`last_admin_activity_at` are not
  changed by such a login (no fake "online").
- `pass_is_need_change` is switched off for the request: cabinets redirect a
  user without a password to the denied password page (redirect loop).
- The bar is echoed on `View::EVENT_BEGIN_BODY` (admin, UPA, site), skipped for
  ajax/pjax and `_sxb[el]` windows. It is fixed at the bottom and lifts
  `.sx-fixed-buttons` above itself.
- Journal: `cms_log` type `impersonation` (`ImpersonationLogRenderer`),
  model = target, `created_by` = administrator; events issue/login/logout/deny,
  IP. Identical refusals are written once a minute. Any `CmsLog` inserted in
  such a login gets `data.impersonated_by = {id, name}` and the feed badge
  «Администратор X от имени пользователя».

## Verify

On a stand keep the administrator on `localhost` and open the link on
`127.0.0.1` (separate cookies = a private window). Check: reuse, expiry, an
admin target and a target above the administrator's rights (no button, direct
URL 403), a denied route and a protected write, the bar, «Выйти», the journal
in the client card «Активность», and that tests/user-sessions.php still passes.
