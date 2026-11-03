# RAPPORT D'EXÉCUTION — v3.46 : AJOUT DE LA TAILLE 3XL SUR TOUT LE TUNNEL
Mandat 4P LP « AUDIT PRÉALABLE ET MOYENNE MAINTENANCE (TAILLE 3XL) » — branche `feat/add-size-3xl`, base main v3.44 (`e8f1af3`). **Poussée sur le dépôt distant — fusion main et déploiement EN ATTENTE DE FEU VERT.**

## 1. Audit préalable (obligatoire avant toute écriture)
- **PROJECT_MAP.md** relu (sections 5-vigesimus-septimo → 5-tricesimus-secundo) + historique size-bug v3.31 (`docs/AUDIT-SIZE-BUG-v3.31.md`, correctif « état actif visible sans hover ») : le comportement des puces (`.is-selected`, fond olive, aria-pressed côté picker) est un CONTRAT — ne pas le perturber.
- **Cartographie des tailles** (git grep XXL/taille/size hors docs) : la liste vit à **UNE SEULE PLACE** — `abaya_base_commerce()` (inc-offers.php L107, commentaire « Tailles communes à toutes les landings — un seul endroit »). Cette fonction alimente le registre v3.40 des DEUX landings (vedette `accueil` L252 + secondaire `produit-1` L401) et, par lui :
  - les puces statiques PHP du formulaire COD (`foreach ($cat['sizes'])`, landing-offer.php L124) ;
  - le picker multi-pièces JS (app.js L92 : `sizeValues` = miroir des boutons statiques du DOM) ;
  - `window.LANDING.catalog.sizes` injecté (functions.php L366) ;
  - les **TROIS whitelists serveur** P0-2 : create-order (L940), multi-pièces `abaya_parse_order_items` (L841), upsell `add_to_order` (L1171) — toutes via `in_array($size, $cat['sizes'], true)`.
- **Exceptions manuelles** : le guide des tailles (dialog `جدول المقاسات`, tableau HTML statique, landing-offer.php L479-483) et la version du thème.
- **CSS** : `.sizes { display:flex; gap:7px; direction:ltr }` + `.size-option` 43×39 px → 6 puces = 293 px < largeur utile mobile 360 px : AUCUNE modification CSS prévue (preuve navigateur exigée à la validation).
- **State du dépôt** : main `e8f1af3` == `origin/main`, arbre propre, 0 branche CAPI résiduelle (mission v3.45 annulée par le client, correctif jamais appliqué).

## 2. Intégration (3 fichiers, +3/−2 lignes — zéro autre fichier)
| Fichier | Modification |
|---|---|
| `inc-offers.php` | `abaya_base_commerce()` : `['S','M','L','XL','XXL']` → `+ '3XL'` — SEULE source : propage automatiquement les 2 landings, les puces, le picker, `window.LANDING` et les 3 whitelists serveur |
| `template-parts/landing-offer.php` | Guide des tailles : ligne `<tr><th>3XL</th><td>180–185 cm</td><td>100–110 kg</td></tr>` (progression homogène +5 cm / +10 kg des lignes S→XXL, tirets identiques) |
| `style.css` | `Version: 3.44 → 3.46` (3.45 = mission CAPI annulée, jamais fusionnée — numéro sauté volontairement) |

**Zéro code superflu** : aucun CSS touché, aucun JS touché, aucun commentaire ajouté dans le thème, aucun fichier temporaire (les sondes de validation vivent hors thème, dans l'infrastructure de test projet). Double intervention garantie par la source unique : la liste des tailles des deux landings est IDENTIQUE bit-à-bit (prouvé au §3.C).

## 3. Validation — 66+43 vérifications dédiées 3XL + non-régression complète == baseline v3.44
### 3.A Sonde serveur dédiée `test_size3xl_v346.php` (mocks WP/WC du banc tunnel) — 23/23
Catalogues vedette ET produit-1 = `['S','M','L','XL','XXL','3XL']` ordre exact · create-order `size=3XL` → commande créée, Item Meta « المقاس = 3XL », prix autoritaire 479 (grille dissociée intacte) · `size=XXXXL` → **422 abaya_invalid_field, zéro commande** (whitelist stricte, aucun élargissement accidentel) · multi-pièces 2 pièces (3XL + M) → accepté, méta « المقاس = 3XL + M », « تفاصيل القطع » régénérée serveur, pack 799 · pièce hors whitelist → 422 · upsell `add_to_order` size=3XL → ligne ajoutée sur la MÊME commande (méta 3XL, premier article M intact) · guide rendu : ligne 3XL sur les DEUX harnais · `window.LANDING` porte 3XL sur les deux landings.

### 3.B Sonde navigateur dédiée `test_size3xl_v346.py` (Playwright Chromium, harnais réel servi :8846) — 43/43
- **A — vedette @1280** : exactement 6 puces S/M/L/XL/XXL/3XL dans cet ordre ; tap 3XL → `.is-selected` + fond olive calculé rgb(58,125,132) sans hover + les 5 autres désélectionnées + `#size-value` = 3XL ; **payload create-order intercepté : `size=3XL`**, couleur/quantité inchangées, SANS `offer` (compat caches) ; guide : dialog ouvert, ligne 3XL = 180–185 cm / 100–110 kg ; zéro erreur JS/page.
- **B — vedette @360 (responsive)** : mêmes états au tap tactile ; **rangée `.sizes` sans débordement interne (scrollWidth ≤ clientWidth) et page sans scroll horizontal** — le point « décalages responsive » du mandat est certifié.
- **C — secondaire produit-1 @360** : liste des tailles **IDENTIQUE** à la vedette (double intervention) ; mêmes états ; payload porte `offer=produit-1` **ET** `size=3XL` ; guide 3XL présent ; zéro erreur.
- **D — picker multi-pièces (offres 2 puis 3)** : chaque pièce propose les 6 tailles ; pièce 1 = 3XL + pièce 2 = M sélectionnées ; passage offre 3 → **conservation par index** (contrat handoff §6) ; `#f_json` contractuel = [3XL, M, 3XL] ; `f_pieces=3`/`f_total=1099` (grille intacte) ; payload POST : `order_items_json` pièce 1 = 3XL, `size` principal = 3XL (1ʳᵉ pièce), quantity/offer_pieces/offer_total corrects ; zéro erreur.

### 3.C Non-régression — TOUT LE BANC v3.44 rejoué (orchestrateur `run_all_v346.sh`)
| Suite | Branche 3XL | Baseline | Verdict |
|---|---|---|---|
| tunnel v340 (create-order, idempotence, anti-flood, whitelists, CAPI) | 53/53 | 53/53 | == |
| TYP page-merci v340 | 22/22 | 22/22 | == |
| dissociation grilles v340 | 25/25 | 25/25 | == |
| purge/intégrité v342 (F = version **3.46** — sonde maintenue) | 67/67 | 67/67 | == |
| reviews v341 ×4 scénarios (11+11+11+10) | 43/43 | 43/43 | == |
| produits ×5 configs (liaisons constantes, grilles) | 5/5 | 5/5 | == |
| GTM statique v344 ×7 scénarios | 62/62 | 62/62 | == |
| GTM navigateur v344 (tuyauterie head/body) | 12/12 | 12/12 | == |
| pricing v340 Playwright (géométrie == harnais référence main `e8f1af3` reconstruit) | 27/27 | 27/27 | == |
| size-bug v331 | **41/44** | 41/44 | == (A7/C8/E4 == baseline ; E5 = assertion de COMPTE 5→6 puces, mise à jour de sonde documentée) |
| images v334 | 13/13 | 13/13 | == |
| validation v335 | 35/35 | 35/35 | == |
| validation v339 | 27/35 | 27/35 | == (8 supersédés attendus) |
| CLS v340 (0,000, témoin main) | 4/4 | 4/4 | == |
| parité critical/styles v338 | 17/17 (rc 0) | 17/17 | == |
| lint `php -l` ×15 + `node --check` ×3 | 0 erreur | 0 | == |

Maintenance d'infrastructure (HORS thème, même convention que les versions précédentes) : harnais `build_harness_v340.sh` (`window.LANDING` 6 tailles = production), sonde purge F1 (3.46), assertion E5 de la sonde size-bug (5 → 6 puces, commentaire de maintenance). Les 404 baseline A7/C8 (ressources absentes du banc, pas du thème) et E4 (image wool-2 du banc) sont inchangées et non liées aux tailles — identiques sur harnais référence main testé à part.

## 4. Fusion & déploiement (APRÈS FEU VERT uniquement)
1. merge `--no-ff feat/add-size-3xl` → main → push → WP Pusher déclenché.
2. Purge du cache LiteSpeed.
3. Vérification propagation : raw GitHub style.css 3.46 + source HTML des deux landings (6 puces + guide 3XL).
4. Test terrain conseillé : commande réelle avec 3XL sur chaque landing → l'admin WooCommerce doit afficher « المقاس = 3XL » sur la ligne d'article.
