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
  `cms.admin-role-access`, `cms.root`, and any target whose RBAC items are not
  a subset of the administrator's. Items = assignments + default roles + all
  descendants by `getChildren()`; `getPermissionsByUser()` is not enough (it
  drops a directly assigned permission and every role). Items with a rule are
  compared by name: an «own»/author/deal-area rule narrows the item to the
  user's own records, which is what the login on behalf is for.
- A link: `issue()` stores only sha256 of a 48-char token, 5 minutes, bound to
  administrator and target. The token travels in the URL fragment; the GET page
  never spends it (link previews), its button POSTs it. `consume()` marks the
  row used with one `updateAll(used_at IS NULL AND expires_at > now) === 1`,
  rechecks rights, then `SessionUser::loginImpersonated()`. No journal entry —
  no link (one transaction) and no login (`endLogin()`).
- The login is a `cms_user_session` row with `impersonator_id`, fixed lifetime
  (1 hour, no idle extension), duration 0 (no remember-me cookie). It requires
  `trackSessions`; there is no unmarked fallback. Everything else reads that
  server-side row (`impersonation->currentSession()`), never a cookie or a
  PHP-session flag. `SessionUser::getCurrentSession()` is memoized per request.
- Every minute of the login the administrator is rechecked; lost rights end it.
  Ending a login is `endLogin()`: a vetoed logout still drops the identity.
- Limits, both layers: `deniedRoutes` (fnmatch over `Action::$uniqueId`:
  passwords, OAuth authorize/register, delete user, 2FA patterns; packages and
  sites append) and class-level model events: `User` protected attributes
  (`password_hash`, `auth_key`, `password_reset_token`) and delete,
  `CmsUserEmail`/`CmsUserPhone` of the target, any write of a linked external
  account (`authClientClasses`: cms-authclient `UserAuthClient`, routes
  `authclient/*`) — such a link would outlive the hour. A new sensitive screen
  adds its route; a new credential or sign-in table adds a model guard.
- The target's `logged_at`/`last_activity_at`/`last_admin_activity_at` are not
  changed by such a login (no fake "online").
- `pass_is_need_change` is switched off for the request: cabinets redirect a
  user without a password to the denied password page (redirect loop).
- The bar is echoed on `View::EVENT_BEGIN_BODY` (admin, UPA, site), skipped for
  ajax/pjax and `_sxb[el]` windows. It is fixed at the bottom and lifts
  `.sx-fixed-buttons` above itself.
- Journal: `cms_log` type `impersonation` (`ImpersonationLogRenderer`),
  model = target, `created_by` = administrator; events issue/login/logout/deny,
  IP (shown only to holders of the permission). The type is in
  `activityLogTypes`: the client card feed shows it. Identical refusals are
  written once a minute (`logRefusal()`); the issue window opens for any holder
  of the permission and journals why it refuses. Any `CmsLog` inserted in such
  a login gets the column `impersonated_by` (m261129_110000; never inside
  `data`, whose shape belongs to its type) and the feed badge
  «Администратор X от имени пользователя».
- `isReady()` (registry, both columns, link table) gates only issuing and using
  links; it caches a positive answer for a day and is not asked for guests.
  Recognising a login on behalf (`currentSession()`) reads only its registry
  record, so code updated ahead of a migration never drops the bar, the limits
  or the recheck of a live login; the recheck then fails closed and ends it.

## Verify

On a stand keep the administrator on `localhost` and open the link on
`127.0.0.1` (separate cookies = a private window). Check: reuse, expiry, an
admin target and a target above the administrator's rights (no button; the
window by its direct URL explains the refusal and journals it), a denied route
and a protected write, the bar, «Выйти», the journal in the client card feed,
and that tests/user-sessions.php still passes.
