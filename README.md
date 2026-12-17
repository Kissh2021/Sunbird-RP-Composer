# RP Composer pour Sunbird

Rédigez vos scènes de roleplay dans Discord, avec ou sans Tupperbox. RP Composer garde un brouillon par salon et découpe les longs textes en messages prêts à insérer.

## Installer le plugin

Pour utiliser l’éditeur complet, il vous faut **Windows x64**, Discord Phoenix lancé avec [Sunbird Desktop](https://github.com/sunbird-tools/sunbird#readme) et le [runtime Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Sunbird télécharge les fichiers du plugin. Vous n’avez rien à compiler.

1. Dans Discord, ouvrez **Paramètres utilisateur → Sunbird → Plugin Catalog**.
2. Cliquez sur **+ Repository** ou sur l’icône **+** intitulée **Add Repository**, selon votre version de Sunbird.
3. Collez cette **URL complète** et cliquez sur **Send**. Si Sunbird demande confirmation, vérifiez l’adresse puis cliquez sur **Add Repository**.

   ```text
   https://raw.githubusercontent.com/Kissh2021/Sunbird-RP-Composer/main/external.json
   ```

4. Recherchez `rp-composer` et cliquez sur **Install** sur la carte de **Kissh2021/Sunbird-RP-Composer**. La mention *Unofficial repository* signifie que le plugin provient d’un dépôt tiers.
5. Pour utiliser l’éditeur complet, choisissez **Allow Native Code** pour `rp-composer` uniquement si vous faites confiance à ce dépôt.
6. Dans **Sunbird → Plugins**, vérifiez que `rp-composer` est activé. Redémarrez Discord via Sunbird si nécessaire.

> [!IMPORTANT]
> Le module Windows affiche l’éditeur dans Discord avec WebView2. Le code natif dispose des mêmes droits que Discord et Sunbird ne peut pas l’isoler. Si vous refusez cette autorisation, seul l’éditeur de secours est disponible.

## Vérifier l’installation sans envoyer de message

Ouvrez un salon textuel et cliquez sur la **plume** dans la barre de saisie, ou appuyez sur **Ctrl + Alt + R**. Si la plume n’apparaît pas dans la barre, regardez dans l’en-tête du salon.

Choisissez **Sans personnage**, écrivez une phrase et cliquez sur **Prévisualiser** pour vérifier le résultat. **Insérer et fermer** place le texte dans le champ Discord. L’envoi reste manuel.

## Ajouter un personnage Tupperbox (facultatif)

Dans **Gérer les personnages**, créez un personnage ou importez un fichier JSON. Le bouton **Demander mon export à Tupperbox** envoie `tul!export` au bot en message privé. Gardez le panneau ouvert jusqu’à la fin de l’import.

## Mettre à jour et sauvegarder

- **Mises à jour** — Gardez le dépôt dans le catalogue. Dans **Sunbird → Updater**, cliquez sur **Check for Updates**, puis sur **Apply Updates** si une mise à jour est proposée. Sunbird peut redemander l’autorisation native.
- **Sauvegarde** — Dans RP Composer, ouvrez **Paramètres → Données → Exporter la sauvegarde complète**. Conservez ce fichier en lieu sûr. Il contient vos personnages, vos modèles et vos brouillons.
- **Installation précédente par fichier** — Après avoir exporté votre sauvegarde, suivez les étapes du catalogue et choisissez **Reinstall** sur la carte de ce dépôt pour recevoir les prochaines mises à jour.

## Dépannage

| Problème | À vérifier |
| --- | --- |
| Le plugin reste introuvable | Utilisez l’URL complète terminée par `/main/external.json`. Le nom court GitHub seul pointe vers un autre emplacement. Cliquez sur **Refresh** et décochez **Hide Installed**. |
| « Éditeur classique indisponible » | Si la demande d’autorisation native est encore ouverte, répondez-y d’abord. Vérifiez ensuite que WebView2 est installé et relancez Discord via Sunbird. |
| « Ouvrez d’abord un salon Discord » malgré un salon ouvert | Vérifiez les mises à jour de Sunbird. Si vos plugins ont aussi disparu, gardez une copie des profils avant toute réinstallation. Voir le [problème de profil sous Discord 2.0.101652](https://github.com/sunbird-tools/sunbird/issues/763). |
