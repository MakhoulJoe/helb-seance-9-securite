# Séance 9 — Réponses aux exercices

## 9.1 Groupes et droits d'accès

- `res.groups` is the model for user groups.
- A Responsable group implies the Bibliothécaire/Utilisateur group through `implied_ids`.
- A read-only access row uses `perm_read=1`, `perm_write=0`, `perm_create=0`, and `perm_unlink=0`.
- Load the XML that defines groups before the access CSV that refers to them.

## 9.2 Record rules

For sessions assigned to a contact, compare `instructor_id` with `user.partner_id.id`:

```python
[('instructor_id', '=', user.partner_id.id)]
```

A group rule for Responsable can allow all records with:

```python
[(1, '=', 1)]
```

Global rules intersect (AND); rules attached to groups union (OR).

## 9.3 Protected fields and actions

Use the full external group ID on the Python field and check the group in a sensitive method:

```python
password = fields.Char(groups='openacademy.group_openacademy_manager')

if not self.env.user.has_group('openacademy.group_openacademy_manager'):
    raise AccessError("Only a manager can validate.")
```

Hiding a field or button in a view only affects the interface; the server-side field or method must enforce access.

## 9.4 Manager approval

- Add the `review` state between `confirm` and `done`.
- `action_submit` moves a record to `review`.
- `action_done` checks `has_group('openacademy.group_openacademy_manager')` and raises `AccessError` for other users.
- The form view only shows the submit button at `confirm`, and the manager-only validation button at `review`; include `review` in the status bar.

The graded purchase request exercise is implemented in [`../biblio_achats/`](../biblio_achats/).
