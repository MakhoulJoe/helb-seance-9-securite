# Séance 9 — Sécurité Odoo

This single repository contains the Séance 9 answers and the completed `biblio_achats` Odoo 19 module. The module is the chapter's graded, machine-based assignment; the online exercises are recorded in [`answers/seance-09.md`](answers/seance-09.md).

## Contents

- `answers/seance-09.md` — concise answers for exercises 9.1–9.4.
- `biblio_achats/` — completed purchase request module.

## Module behavior

- Bibliothécaires can read, create, and edit requests, but cannot delete them. They only see requests assigned to them.
- Responsables inherit the Bibliothécaire group, can see all requests, and have full access. The administrator is assigned to the Responsable group.
- A request moves through Brouillon → Envoyée → À valider → Commandée. Only a Responsable can validate it; the model method enforces this even when called without the form button.
- The Achats de livres menu is available to Bibliothécaires and Responsables.

## Install

Add the `biblio_achats` directory to an Odoo 19 addons path, update the Apps list, and install **Médiathèque — demandes d'achat**. The module manifest loads security groups and record rules before the access CSV that references those groups.
