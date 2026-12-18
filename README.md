# Tazzdel-Biwaire Village des Collines Card

Le village des collines **animé** de tazzdel. En carte Home Assistant, avec tes données en direct.

![Village des Collines](images/village.jpg)

La carte détecte toute seule les batteries **Izypower / Isypower** ou **Zendure**, ainsi que le compteur réseau, le solaire, la voiture et le ballon.

> 💡 **Détection automatique** : laisse-la faire à l’installation, puis corrige dans l’éditeur visuel (section « Capteurs ») ou en YAML les capteurs qui ne sont pas les bons (réseau, voiture, solaire…). Ce que tu saisis a toujours la priorité sur la détection.

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/Tazzdel-Biwaire-village-card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

```yaml
type: custom:tazzdel-biwaire-village-card
```

Tout se règle dans l'éditeur visuel. Remplis seulement ce qui est mal détecté.

```yaml
card_title: Mon titre        # facultatif
grid: sensor.xxx_total_active_power        # + = achat
solar: sensor.xxx_output_power
batteries:
  - name: Batterie 1
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out          # + = décharge
```

## Crédits

Création : **tazzdel** · Intégration en carte : **Biwaire**

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant les auteurs et sous la même licence.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.
