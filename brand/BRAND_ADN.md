# JS-Innov.IA — Bible ADN canonique

Statut : **production / documenté depuis le site publié**  
Dernier alignement : 2026-12-07

## Source de vérité
Cette bible décrit l'identité réellement présente sur `jsinnovia.com`. Le runtime de référence est `index.html`.

## Identité
- Marque : **JS-Innov.IA**
- Positionnement : intelligence artificielle, automatisation, sites/applications intelligents et création digitale.
- Signature éditoriale visible : **Automatisation intelligente amplifiée par l’humain**.
- Signature de pied : **WHEN VISION MEETS INTELLIGENCE**.
- Ton : technologique, premium, clair, humain ; ne pas basculer vers l'ADN d'une marque cliente.

## Palette canonique actuelle
- Or : `#D4AF37`
- Or lumineux : `#F5CF41`
- Violet : `#7C3AED`
- Cyan : `#06B6D4`
- Fond nuit : `#060610`
- Blanc : `#FFFFFF`
- Cartes : `rgba(255,255,255,0.03)`
- Bordures : `rgba(255,255,255,0.08)`

## Typographie et composition
- UI actuelle : Segoe UI / system-ui / sans-serif.
- Titres : gras, compacts, très lisibles.
- Accents : gradients or → or lumineux → violet ; cyan réservé aux liens/points technologiques.
- Fonds sombres, halos contrôlés, pas de surcharge néon.

## Logo officiel (master depuis 2026-12-07)
Le logo graphique canonique vit dans `brand/logo/`. Il a été créé en décembre 2026 à la demande du propriétaire de la marque et remplace l'ancien phénix raster (`logo-phenix.webp`, `og-logo.png`) ainsi que l'usage du compagnon robot comme favicon.

**Concept : « Vision meets intelligence ».** Un monogramme **JS** tracé en or dans un anneau or, sur disque nuit. Le point du J et le nœud qui sort de l'anneau sont cyan : ce sont les « points technologiques » de la charte. Le trait fin qui relie le S au nœud représente la connexion entre l'humain et l'IA. Aucune plume, aile ni mascotte.

| Fichier | Usage |
|---|---|
| `jsinnovia-emblem.svg` | Emblème principal (master vectoriel) |
| `logo-horizontal-dark.svg` / `-light.svg` | En-têtes de site, signatures e-mail, documents |
| `logo-stacked-dark.svg` / `-light.svg` | Couvertures, réseaux sociaux, affiches (avec signature) |
| `jsinnovia-emblem-gold.svg` / `-white.svg` / `-night.svg` | Versions monochromes (impression, gravure, filigrane) |
| `favicon.svg`, `favicon.ico`, `favicon-32.png` | Favicons (traits épaissis pour les petites tailles) |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Icônes d'application / PWA |
| `jsinnovia-emblem-512.png`, `-256.png`, `-256.webp` | Raster pour les outils qui ne lisent pas le SVG |
| `og-image.png` (+ source `og-image.svg`) | Partage réseaux sociaux 1200 × 630 |
| `preview.html` | Planche d'aperçu de toutes les déclinaisons |

Le mot « JS-Innov.IA » des lockups est vectorisé (Inter Black, licence OFL) : « JS- » en blanc (ou nuit sur fond clair), « Innov.IA » en dégradé or → or lumineux → violet.

### Règles d'usage
- Taille minimale : emblème 24 px (en dessous, utiliser `favicon.svg`), lockup horizontal 120 px de large.
- Zone de protection : un quart du diamètre de l'emblème tout autour.
- Fonds : nuit `#060610` de préférence ; sur fond clair, utiliser les versions `-light`.
- Ne pas recolorer, déformer, ajouter d'effets, ni remplacer le monogramme par une autre lettre ou un motif.
- Un agent utilise ces fichiers tels quels : il ne redessine ni ne régénère le logo. Toute évolution passe par une décision du propriétaire et une mise à jour de cette section.

## Cloisonnement de marque
Les réalisations et produits listés sur le site (Synergie Dour, Miss & Mister Dour, Fashionist'ART, HainoFlow, etc.) gardent leur propre ADN. Leur palette, logo ou mascotte ne devient jamais un élément de l'identité JS-Innov.IA.

## Règles Elynea / agents
1. Lire `brand/brand.manifest.json` puis cette Bible avant toute génération.
2. Utiliser uniquement les tokens de cette identité pour un support JS-Innov.IA.
3. Pour un support d'une marque cliente, basculer vers la Bible de cette marque et ne conserver JS-Innov.IA qu'en crédit si sa règle l'autorise.
4. Ne jamais fabriquer de logo ou de claim absent des sources ; utiliser uniquement les fichiers de `brand/logo/`.
5. En cas de conflit entre une ancienne planche et le runtime actuel, bloquer et signaler l'écart.

## Motifs exclusifs d'autres marques
- La **plume** appartient exclusivement au fil conducteur de campagne **Miss & Mister Dour 2027**.
- Elle est interdite comme motif d'identité JS-Innov.IA, décor récurrent, halo, particule signature, icône ou élément de logo.
- Une collaboration ou un crédit JS-Innov.IA sur un support Miss & Mister Dour ne transfère jamais ce motif à la marque mère.
